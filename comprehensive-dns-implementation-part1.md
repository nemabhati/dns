# Complete Multi-Tenant DNS Management System Implementation Guide
# ALL STEPS - From Installation to Production

## Table of Contents
- Phase 1: System Dependencies & PowerDNS Installation
- Phase 2: dnsdist Installation & Configuration  
- Phase 3: Multi-Tenant Database Schema Setup
- Phase 4: Flask Backend Implementation
- Phase 5: React Frontend Dashboard Implementation
- Phase 6: Integration & Production Setup
- Phase 7: Testing & Validation
- Phase 8: Production Deployment & Security
- Phase 9: Monitoring & Maintenance
- Phase 10: Troubleshooting Guide

---

## Phase 1: System Dependencies & PowerDNS Installation

### Step 1.1: System Preparation

```bash
# Update system and install dependencies
sudo apt update && sudo apt upgrade -y

# Install required packages
sudo apt install -y curl wget git nginx mysql-server mysql-client
sudo apt install -y software-properties-common apt-transport-https
sudo apt install -y build-essential python3-dev python3-pip nodejs npm
sudo apt install -y net-tools dnsutils htop vim

# Install additional tools
sudo apt install -y fail2ban ufw certbot python3-certbot-nginx

# Create project directory structure
sudo mkdir -p /opt/dns-management/{backend,frontend,config,scripts,logs,backups}
sudo chown -R $USER:$USER /opt/dns-management

# Configure firewall
sudo ufw allow OpenSSH
sudo ufw allow 53/tcp
sudo ufw allow 53/udp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 8081/tcp  # PowerDNS API (internal only)
sudo ufw allow 8083/tcp  # dnsdist console (internal only)
sudo ufw allow 5000/tcp  # Flask backend (internal only)
sudo ufw --force enable

# Verify firewall status
sudo ufw status verbose
```

### Step 1.2: MySQL Database Setup

```bash
# Secure MySQL installation
sudo mysql_secure_installation
# Answer: Y, 2, Y, Y, Y, Y

# Create databases and users
sudo mysql -u root -p << 'EOF'
-- Create databases
CREATE DATABASE powerdns CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE dns_management CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- Create users with secure passwords
CREATE USER 'powerdns'@'localhost' IDENTIFIED BY 'PowerDNS_Secure_Pass_2025!';
CREATE USER 'dashboard'@'localhost' IDENTIFIED BY 'Dashboard_Secure_Pass_2025!';

-- Grant privileges
GRANT ALL PRIVILEGES ON powerdns.* TO 'powerdns'@'localhost';
GRANT ALL PRIVILEGES ON dns_management.* TO 'dashboard'@'localhost';
FLUSH PRIVILEGES;

-- Show databases to verify
SHOW DATABASES;
EOF

# Test database connections
mysql -u powerdns -p'PowerDNS_Secure_Pass_2025!' -e "SELECT 'PowerDNS DB Connected';"
mysql -u dashboard -p'Dashboard_Secure_Pass_2025!' -e "SELECT 'Dashboard DB Connected';"
```

### Step 1.3: PowerDNS Installation

```bash
# Add PowerDNS repository
curl https://repo.powerdns.com/FD380FBB-pub.asc | sudo apt-key add -
echo "deb [arch=amd64] http://repo.powerdns.com/ubuntu focal-auth-48 main" | sudo tee /etc/apt/sources.list.d/pdns.list

# Update package list
sudo apt update

# Install PowerDNS Authoritative Server
sudo apt install -y pdns-server pdns-backend-mysql

# Create PowerDNS database schema
mysql -u powerdns -p'PowerDNS_Secure_Pass_2025!' powerdns < /usr/share/pdns-backend-mysql/schema/schema.mysql.sql

# Verify schema creation
mysql -u powerdns -p'PowerDNS_Secure_Pass_2025!' powerdns -e "SHOW TABLES;"
```

### Step 1.4: PowerDNS Configuration

```bash
# Generate secure API key
PDNS_API_KEY=$(openssl rand -base64 32)
echo "PowerDNS API Key: $PDNS_API_KEY"
echo $PDNS_API_KEY | sudo tee /opt/dns-management/config/pdns-api-key.txt

# Create PowerDNS configuration
sudo tee /etc/powerdns/pdns.conf << EOF
#################################
# PowerDNS Authoritative Server Configuration
# Multi-Tenant DNS Management System
#################################

# Allow AXFR only from localhost
allow-axfr-ips=127.0.0.0/8,::1

# API Configuration
api=yes
api-key=$PDNS_API_KEY

# Web server for API
webserver=yes
webserver-address=127.0.0.1
webserver-allow-from=127.0.0.1,::1
webserver-port=8081

# Backend configuration
launch=gmysql

# MySQL Backend Configuration
gmysql-host=127.0.0.1
gmysql-port=3306
gmysql-dbname=powerdns
gmysql-user=powerdns
gmysql-password=PowerDNS_Secure_Pass_2025!
gmysql-dnssec=yes

# DNS Configuration
default-ttl=3600
disable-axfr=yes
local-address=0.0.0.0
local-port=5300
master=yes
slave=no

# Logging
version-string=powerdns
logging-facility=0
loglevel=4
log-dns-details=no
log-dns-queries=no

# Security
security-poll-suffix=
EOF

# Start and enable PowerDNS
sudo systemctl enable pdns
sudo systemctl start pdns

# Check PowerDNS status
sudo systemctl status pdns

# Test PowerDNS API
sleep 5
curl -H "X-API-Key: $PDNS_API_KEY" http://127.0.0.1:8081/api/v1/servers/localhost
```

---

## Phase 2: dnsdist Installation & Configuration

### Step 2.1: Install dnsdist

```bash
# Install dnsdist
sudo apt install -y dnsdist

# Create dnsdist directories
sudo mkdir -p /etc/dnsdist/conf.d
sudo mkdir -p /var/log/dnsdist
sudo chown dnsdist:dnsdist /var/log/dnsdist
```

### Step 2.2: dnsdist Configuration

```bash
# Generate secure keys for dnsdist
DNSDIST_CONTROL_KEY=$(openssl rand -base64 32)
DNSDIST_WEB_PASSWORD=$(openssl rand -base64 16)
DNSDIST_API_KEY=$(openssl rand -base64 32)

echo "dnsdist Control Key: $DNSDIST_CONTROL_KEY"
echo "dnsdist Web Password: $DNSDIST_WEB_PASSWORD"
echo "dnsdist API Key: $DNSDIST_API_KEY"

# Save keys for later use
echo $DNSDIST_CONTROL_KEY | sudo tee /opt/dns-management/config/dnsdist-control-key.txt
echo $DNSDIST_WEB_PASSWORD | sudo tee /opt/dns-management/config/dnsdist-web-password.txt
echo $DNSDIST_API_KEY | sudo tee /opt/dns-management/config/dnsdist-api-key.txt

# Create main dnsdist configuration
sudo tee /etc/dnsdist/dnsdist.conf << EOF
-- dnsdist Configuration for Multi-Tenant DNS Management
-- Generated on $(date)

-- Control and API Configuration
setKey("$DNSDIST_CONTROL_KEY")
controlSocket("127.0.0.1:5199")

-- Web server for API and statistics
webserver("127.0.0.1:8083")
setWebserverConfig({
    password = "$DNSDIST_WEB_PASSWORD",
    apiKey = "$DNSDIST_API_KEY",
    customHeaders = {["Access-Control-Allow-Origin"] = "*"}
})

-- Listen configuration
setLocal("0.0.0.0:53", {
    doTCP = true,
    reusePort = true,
    tcpFastOpenQueueSize = 1024
})

-- ACL Configuration - Allow queries from anywhere (adjust as needed)
setACL({"0.0.0.0/0", "::/0"})

-- Backend PowerDNS server configuration
newServer({
    address = "127.0.0.1:5300",
    name = "powerdns-auth-primary",
    pool = "authoritative",
    qps = 1000,
    checkName = "health.check.local",
    checkType = "SOA",
    maxCheckFailures = 3,
    mustResolve = false
})

-- Additional pools for different tenant tiers
newServer({
    address = "127.0.0.1:5300",
    name = "powerdns-premium",
    pool = "premium",
    qps = 2000,
    weight = 10
})

newServer({
    address = "127.0.0.1:5300",
    name = "powerdns-basic",
    pool = "basic",
    qps = 500,
    weight = 5
})

-- Rate limiting rules (global)
addAction(MaxQPSIPRule(200), DropAction())
addAction(MaxQPSIPRule(150), DelayAction(1000))
addAction(MaxQPSIPRule(100), DelayAction(500))

-- DDoS protection
addAction(QTypeRule(DNSQType.ANY), DropAction())
addAction(RegexRule(".*\\..*\\..*\\..*\\..*\\..*\\..*\\..*"), DropAction())

-- Default routing
addAction(AllRule(), PoolAction("authoritative"))

-- Packet Cache configuration
pc = newPacketCache(1000000, {
    maxTTL = 86400,
    minTTL = 60,
    temporaryFailureTTL = 60,
    staleTTL = 60,
    dontAge = false
})
getPool("authoritative"):setCache(pc)

-- Logging configuration
addAction(AllRule(), LogAction("/var/log/dnsdist/queries.log"))

-- Load balancing policy
setServerPolicy(leastOutstanding)

-- Prometheus metrics
setPrometheusServer("127.0.0.1:9253")

-- Custom Lua functions for tenant management
function showTenantStats()
    local stats = {}
    stats["total_queries"] = getStatisticsCounters()["queries"]
    stats["cache_hits"] = getStatisticsCounters()["cache-hits"] or 0
    stats["cache_misses"] = getStatisticsCounters()["cache-misses"] or 0
    return stats
end

function updateTenantRules(tenant_id, rules)
    -- This will be extended for tenant-specific rules
    infolog("Updating rules for tenant: " .. tenant_id)
    return true
end

function setTenantRateLimit(tenant_id, limit)
    -- This will be extended for tenant-specific rate limiting
    infolog("Setting rate limit for tenant " .. tenant_id .. " to " .. limit)
    return true
end

-- Health check function
function healthCheck()
    return "dnsdist is running"
end

-- Error handling
function maintenance()
    return "DNS service temporarily unavailable"
end

-- Custom statistics
function getCustomStats()
    local stats = getStatisticsCounters()
    local custom = {}
    custom["queries_per_second"] = stats["queries"] or 0
    custom["responses_per_second"] = stats["responses"] or 0
    custom["cache_hit_rate"] = 0
    
    if stats["queries"] and stats["queries"] > 0 then
        local hits = stats["cache-hits"] or 0
        custom["cache_hit_rate"] = (hits / stats["queries"]) * 100
    end
    
    return custom
end

infolog("dnsdist configuration loaded successfully")
EOF

# Set proper permissions
sudo chown root:dnsdist /etc/dnsdist/dnsdist.conf
sudo chmod 640 /etc/dnsdist/dnsdist.conf

# Start and enable dnsdist
sudo systemctl enable dnsdist
sudo systemctl start dnsdist

# Check dnsdist status
sudo systemctl status dnsdist

# Test dnsdist
sleep 5
dig @127.0.0.1 google.com
```

---

## Phase 3: Multi-Tenant Database Schema Setup

### Step 3.1: Complete Database Schema Creation

```bash
# Create the comprehensive multi-tenant database schema
mysql -u dashboard -p'Dashboard_Secure_Pass_2025!' dns_management << 'EOF'
-- Multi-Tenant DNS Management Database Schema
-- Complete implementation for PowerDNS integration and multi-tenancy

-- Enable foreign key checks
SET foreign_key_checks = 1;

-- Tenants table - Core multi-tenancy
CREATE TABLE tenants (
    id VARCHAR(64) PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    contact_email VARCHAR(255),
    contact_phone VARCHAR(20),
    api_key VARCHAR(255) UNIQUE NOT NULL,
    billing_email VARCHAR(255),
    company_size ENUM('startup', 'small', 'medium', 'large', 'enterprise') DEFAULT 'small',
    industry VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    status ENUM('active', 'suspended', 'inactive', 'trial') DEFAULT 'active',
    plan_type ENUM('basic', 'premium', 'enterprise', 'custom') DEFAULT 'basic',
    max_zones INT DEFAULT 10,
    max_records_per_zone INT DEFAULT 100,
    max_queries_per_month BIGINT DEFAULT 1000000,
    rate_limit_qps INT DEFAULT 100,
    allowed_record_types JSON DEFAULT NULL,
    settings JSON DEFAULT NULL,
    billing_cycle ENUM('monthly', 'yearly') DEFAULT 'monthly',
    next_billing_date DATE,
    trial_ends_at TIMESTAMP NULL,
    
    INDEX idx_status (status),
    INDEX idx_plan (plan_type),
    INDEX idx_created (created_at),
    INDEX idx_billing_date (next_billing_date)
) ENGINE=InnoDB CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- Tenant users management
CREATE TABLE tenant_users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    tenant_id VARCHAR(64) NOT NULL,
    username VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    role ENUM('admin', 'editor', 'viewer', 'billing') DEFAULT 'viewer',
    permissions JSON DEFAULT NULL,
    last_login TIMESTAMP NULL,
    login_count INT DEFAULT 0,
    failed_login_attempts INT DEFAULT 0,
    locked_until TIMESTAMP NULL,
    password_changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    two_factor_secret VARCHAR(32) NULL,
    two_factor_enabled BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    status ENUM('active', 'inactive', 'pending_verification') DEFAULT 'active',
    email_verified BOOLEAN DEFAULT FALSE,
    email_verification_token VARCHAR(255) NULL,
    password_reset_token VARCHAR(255) NULL,
    password_reset_expires TIMESTAMP NULL,
    
    FOREIGN KEY (tenant_id) REFERENCES tenants(id) ON DELETE CASCADE ON UPDATE CASCADE,
    UNIQUE KEY unique_tenant_email (tenant_id, email),
    INDEX idx_email (email),
    INDEX idx_status (status),
    INDEX idx_last_login (last_login),
    INDEX idx_tenant_role (tenant_id, role)
) ENGINE=InnoDB CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- DNS zones with comprehensive tenant association
CREATE TABLE dns_zones (
    id INT AUTO_INCREMENT PRIMARY KEY,
    tenant_id VARCHAR(64) NOT NULL,
    name VARCHAR(255) NOT NULL,
    type ENUM('Master', 'Native', 'Slave', 'Forward') DEFAULT 'Master',
    master_servers TEXT NULL,
    account VARCHAR(40) NULL,
    status ENUM('active', 'inactive', 'pending', 'error') DEFAULT 'active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    last_check TIMESTAMP NULL,
    last_error TEXT NULL,
    serial_number BIGINT DEFAULT NULL,
    refresh_interval INT DEFAULT 10800,
    retry_interval INT DEFAULT 3600,
    expire_interval INT DEFAULT 604800,
    minimum_ttl INT DEFAULT 86400,
    dnssec_enabled BOOLEAN DEFAULT FALSE,
    dnssec_keys JSON DEFAULT NULL,
    zone_template_id INT NULL,
    auto_ptr BOOLEAN DEFAULT FALSE,
    
    FOREIGN KEY (tenant_id) REFERENCES tenants(id) ON DELETE CASCADE ON UPDATE CASCADE,
    UNIQUE KEY unique_zone_name (name),
    INDEX idx_tenant_zones (tenant_id),
    INDEX idx_zone_status (status),
    INDEX idx_zone_type (type),
    INDEX idx_last_check (last_check)
) ENGINE=InnoDB CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- DNS records with full feature support
CREATE TABLE dns_records (
    id INT AUTO_INCREMENT PRIMARY KEY,
    zone_id INT NOT NULL,
    tenant_id VARCHAR(64) NOT NULL,
    name VARCHAR(255) NOT NULL,
    type ENUM('A', 'AAAA', 'CNAME', 'MX', 'NS', 'PTR', 'SRV', 'TXT', 'SOA', 'CAA', 'SSHFP', 'TLSA') NOT NULL,
    content TEXT NOT NULL,
    ttl INT NOT NULL DEFAULT 3600,
    priority INT DEFAULT NULL,
    weight INT DEFAULT NULL,
    port INT DEFAULT NULL,
    target VARCHAR(255) DEFAULT NULL,
    disabled BOOLEAN DEFAULT FALSE,
    comment TEXT NULL,
    created_by INT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (zone_id) REFERENCES dns_zones(id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (tenant_id) REFERENCES tenants(id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (created_by) REFERENCES tenant_users(id) ON DELETE SET NULL,
    INDEX idx_zone_records (zone_id),
    INDEX idx_tenant_records (tenant_id),
    INDEX idx_record_type (type),
    INDEX idx_record_name (name),
    INDEX idx_record_disabled (disabled),
    CONSTRAINT unique_record UNIQUE (zone_id, name, type)
) ENGINE=InnoDB CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- Zone templates for quick zone creation
CREATE TABLE zone_templates (
    id INT AUTO_INCREMENT PRIMARY KEY,
    tenant_id VARCHAR(64) NULL,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    template_data JSON NOT NULL,
    is_public BOOLEAN DEFAULT FALSE,
    category VARCHAR(50) DEFAULT 'custom',
    created_by INT NULL,
    usage_count INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (tenant_id) REFERENCES tenants(id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (created_by) REFERENCES tenant_users(id) ON DELETE SET NULL,
    INDEX idx_tenant_templates (tenant_id),
    INDEX idx_template_category (category),
    INDEX idx_template_public (is_public)
) ENGINE=InnoDB CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- dnsdist configurations per tenant
CREATE TABLE dnsdist_configs (
    id INT AUTO_INCREMENT PRIMARY KEY,
    tenant_id VARCHAR(64) NOT NULL,
    config_name VARCHAR(100) NOT NULL,
    config_type ENUM('pool', 'rule', 'ratelimit', 'cache', 'acl', 'healthcheck') NOT NULL,
    config_data JSON NOT NULL,
    is_active BOOLEAN DEFAULT TRUE,
    priority INT DEFAULT 100,
    created_by INT NULL,
    applied_at TIMESTAMP NULL,
    last_error TEXT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (tenant_id) REFERENCES tenants(id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (created_by) REFERENCES tenant_users(id) ON DELETE SET NULL,
    INDEX idx_tenant_configs (tenant_id),
    INDEX idx_config_type (config_type),
    INDEX idx_config_active (is_active),
    INDEX idx_config_priority (priority),
    UNIQUE KEY unique_tenant_config_name (tenant_id, config_name)
) ENGINE=InnoDB CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- DNS query statistics and monitoring
CREATE TABLE dns_query_stats (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    tenant_id VARCHAR(64) NULL,
    zone_name VARCHAR(255) NULL,
    query_type VARCHAR(10) NOT NULL,
    client_ip VARCHAR(45) NOT NULL,
    client_country VARCHAR(2) NULL,
    response_code VARCHAR(10) NOT NULL,
    response_time_ms INT NOT NULL,
    cache_hit BOOLEAN DEFAULT FALSE,
    query_size INT NOT NULL DEFAULT 0,
    response_size INT NOT NULL DEFAULT 0,
    protocol ENUM('udp', 'tcp', 'https', 'tls') DEFAULT 'udp',
    query_timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (tenant_id) REFERENCES tenants(id) ON DELETE SET NULL ON UPDATE CASCADE,
    INDEX idx_tenant_stats (tenant_id, query_timestamp),
    INDEX idx_zone_stats (zone_name, query_timestamp),
    INDEX idx_client_ip (client_ip, query_timestamp),
    INDEX idx_query_type (query_type),
    INDEX idx_response_code (response_code),
    INDEX idx_timestamp (query_timestamp)
    
) ENGINE=InnoDB CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci
PARTITION BY RANGE (UNIX_TIMESTAMP(query_timestamp)) (
    PARTITION p_current VALUES LESS THAN (UNIX_TIMESTAMP('2025-10-01')),
    PARTITION p_future VALUES LESS THAN MAXVALUE
);

-- API access logs for security and monitoring
CREATE TABLE api_access_logs (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    tenant_id VARCHAR(64) NULL,
    user_id INT NULL,
    endpoint VARCHAR(255) NOT NULL,
    method VARCHAR(10) NOT NULL,
    request_data JSON DEFAULT NULL,
    response_status INT NOT NULL,
    response_time_ms INT NOT NULL,
    ip_address VARCHAR(45) NOT NULL,
    user_agent TEXT NULL,
    api_key_used VARCHAR(64) NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (tenant_id) REFERENCES tenants(id) ON DELETE SET NULL ON UPDATE CASCADE,
    FOREIGN KEY (user_id) REFERENCES tenant_users(id) ON DELETE SET NULL ON UPDATE CASCADE,
    INDEX idx_tenant_logs (tenant_id, created_at),
    INDEX idx_user_logs (user_id, created_at),
    INDEX idx_endpoint_logs (endpoint, created_at),
    INDEX idx_ip_logs (ip_address, created_at),
    INDEX idx_status_logs (response_status)
) ENGINE=InnoDB CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- System configuration and settings
CREATE TABLE system_config (
    id INT AUTO_INCREMENT PRIMARY KEY,
    config_key VARCHAR(100) UNIQUE NOT NULL,
    config_value JSON NOT NULL,
    config_type ENUM('string', 'number', 'boolean', 'json', 'array') DEFAULT 'string',
    description TEXT,
    is_secret BOOLEAN DEFAULT FALSE,
    editable BOOLEAN DEFAULT TRUE,
    category VARCHAR(50) DEFAULT 'general',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    INDEX idx_config_category (category),
    INDEX idx_config_editable (editable)
) ENGINE=InnoDB CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- Notifications and alerts
CREATE TABLE notifications (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    tenant_id VARCHAR(64) NULL,
    user_id INT NULL,
    type ENUM('info', 'warning', 'error', 'success') DEFAULT 'info',
    title VARCHAR(255) NOT NULL,
    message TEXT NOT NULL,
    data JSON DEFAULT NULL,
    is_read BOOLEAN DEFAULT FALSE,
    expires_at TIMESTAMP NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (tenant_id) REFERENCES tenants(id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (user_id) REFERENCES tenant_users(id) ON DELETE CASCADE ON UPDATE CASCADE,
    INDEX idx_tenant_notifications (tenant_id, is_read, created_at),
    INDEX idx_user_notifications (user_id, is_read, created_at),
    INDEX idx_notification_type (type),
    INDEX idx_expires_at (expires_at)
) ENGINE=InnoDB CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- User sessions management
CREATE TABLE user_sessions (
    id VARCHAR(128) PRIMARY KEY,
    user_id INT NOT NULL,
    tenant_id VARCHAR(64) NOT NULL,
    ip_address VARCHAR(45),
    user_agent TEXT,
    last_activity TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    expires_at TIMESTAMP NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES tenant_users(id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (tenant_id) REFERENCES tenants(id) ON DELETE CASCADE ON UPDATE CASCADE,
    INDEX idx_user_sessions (user_id),
    INDEX idx_expires (expires_at),
    INDEX idx_last_activity (last_activity)
) ENGINE=InnoDB CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- Audit trail for all changes
CREATE TABLE audit_log (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    tenant_id VARCHAR(64) NULL,
    user_id INT NULL,
    entity_type VARCHAR(50) NOT NULL,
    entity_id VARCHAR(64) NOT NULL,
    action ENUM('create', 'update', 'delete', 'view') NOT NULL,
    old_values JSON DEFAULT NULL,
    new_values JSON DEFAULT NULL,
    ip_address VARCHAR(45) NULL,
    user_agent TEXT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (tenant_id) REFERENCES tenants(id) ON DELETE SET NULL ON UPDATE CASCADE,
    FOREIGN KEY (user_id) REFERENCES tenant_users(id) ON DELETE SET NULL ON UPDATE CASCADE,
    INDEX idx_tenant_audit (tenant_id, created_at),
    INDEX idx_user_audit (user_id, created_at),
    INDEX idx_entity_audit (entity_type, entity_id, created_at),
    INDEX idx_action_audit (action, created_at)
) ENGINE=InnoDB CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- Insert default system configurations
INSERT INTO system_config (config_key, config_value, config_type, description, category) VALUES
('powerdns_api_url', '"http://127.0.0.1:8081/api/v1"', 'string', 'PowerDNS API endpoint URL', 'dns'),
('dnsdist_api_url', '"http://127.0.0.1:8083"', 'string', 'dnsdist API endpoint URL', 'dns'),
('default_nameservers', '["ns1.yourdomain.com", "ns2.yourdomain.com"]', 'array', 'Default nameservers for new zones', 'dns'),
('max_query_history_days', '90', 'number', 'Days to keep DNS query statistics', 'monitoring'),
('default_ttl', '3600', 'number', 'Default TTL for DNS records', 'dns'),
('max_zones_basic', '10', 'number', 'Maximum zones for basic plan', 'limits'),
('max_zones_premium', '100', 'number', 'Maximum zones for premium plan', 'limits'),
('max_zones_enterprise', '1000', 'number', 'Maximum zones for enterprise plan', 'limits'),
('rate_limit_basic', '100', 'number', 'Rate limit QPS for basic plan', 'limits'),
('rate_limit_premium', '1000', 'number', 'Rate limit QPS for premium plan', 'limits'),
('rate_limit_enterprise', '10000', 'number', 'Rate limit QPS for enterprise plan', 'limits'),
('session_timeout_hours', '24', 'number', 'Session timeout in hours', 'security'),
('max_failed_login_attempts', '5', 'number', 'Maximum failed login attempts before lockout', 'security'),
('lockout_duration_minutes', '30', 'number', 'Account lockout duration in minutes', 'security'),
('email_verification_required', 'true', 'boolean', 'Require email verification for new users', 'security'),
('two_factor_required', 'false', 'boolean', 'Require two-factor authentication', 'security');

-- Insert some default zone templates
INSERT INTO zone_templates (tenant_id, name, description, template_data, is_public, category) VALUES
(NULL, 'Basic Website', 'Basic zone template for websites', 
 '{"records": [{"name": "@", "type": "A", "content": "192.0.2.1", "ttl": 3600}, {"name": "www", "type": "CNAME", "content": "@", "ttl": 3600}, {"name": "@", "type": "MX", "content": "10 mail", "ttl": 3600}]}', 
 true, 'website'),
(NULL, 'Email Server', 'Template for email server setup', 
 '{"records": [{"name": "@", "type": "A", "content": "192.0.2.2", "ttl": 3600}, {"name": "@", "type": "MX", "content": "10 mail", "ttl": 3600}, {"name": "mail", "type": "A", "content": "192.0.2.2", "ttl": 3600}, {"name": "@", "type": "TXT", "content": "v=spf1 mx -all", "ttl": 3600}]}', 
 true, 'email'),
(NULL, 'CDN Setup', 'Template for CDN configuration', 
 '{"records": [{"name": "@", "type": "A", "content": "192.0.2.3", "ttl": 300}, {"name": "www", "type": "CNAME", "content": "cdn.example.com", "ttl": 300}, {"name": "static", "type": "CNAME", "content": "cdn.example.com", "ttl": 300}]}', 
 true, 'cdn');

-- Create views for easier querying
CREATE VIEW tenant_summary AS
SELECT 
    t.id,
    t.name,
    t.status,
    t.plan_type,
    COUNT(DISTINCT tu.id) as user_count,
    COUNT(DISTINCT dz.id) as zone_count,
    COUNT(DISTINCT dr.id) as record_count,
    t.created_at
FROM tenants t
LEFT JOIN tenant_users tu ON t.id = tu.tenant_id AND tu.status = 'active'
LEFT JOIN dns_zones dz ON t.id = dz.tenant_id AND dz.status = 'active'  
LEFT JOIN dns_records dr ON dz.id = dr.zone_id AND dr.disabled = FALSE
WHERE t.status = 'active'
GROUP BY t.id, t.name, t.status, t.plan_type, t.created_at;

-- Create stored procedures for common operations
DELIMITER //

CREATE PROCEDURE CreateTenant(
    IN p_tenant_id VARCHAR(64),
    IN p_name VARCHAR(255),
    IN p_contact_email VARCHAR(255),
    IN p_plan_type ENUM('basic', 'premium', 'enterprise', 'custom')
)
BEGIN
    DECLARE api_key VARCHAR(255);
    DECLARE max_zones_val INT;
    DECLARE rate_limit_val INT;
    
    -- Generate API key
    SET api_key = CONCAT('api_', REPLACE(UUID(), '-', ''));
    
    -- Set limits based on plan type
    CASE p_plan_type
        WHEN 'basic' THEN 
            SET max_zones_val = 10;
            SET rate_limit_val = 100;
        WHEN 'premium' THEN 
            SET max_zones_val = 100;
            SET rate_limit_val = 1000;
        WHEN 'enterprise' THEN 
            SET max_zones_val = 1000;
            SET rate_limit_val = 10000;
        ELSE 
            SET max_zones_val = 10;
            SET rate_limit_val = 100;
    END CASE;
    
    INSERT INTO tenants (
        id, name, contact_email, api_key, plan_type, 
        max_zones, rate_limit_qps, status
    ) VALUES (
        p_tenant_id, p_name, p_contact_email, api_key, p_plan_type,
        max_zones_val, rate_limit_val, 'active'
    );
    
    SELECT 'Tenant created successfully' as message, api_key;
END //

DELIMITER ;

-- Enable event scheduler for cleanup tasks
SET GLOBAL event_scheduler = ON;

-- Create events for automatic cleanup
DELIMITER //

CREATE EVENT cleanup_old_query_stats
ON SCHEDULE EVERY 1 DAY
DO
BEGIN
    DELETE FROM dns_query_stats 
    WHERE query_timestamp < DATE_SUB(NOW(), INTERVAL 90 DAY);
END //

CREATE EVENT cleanup_expired_sessions
ON SCHEDULE EVERY 1 HOUR
DO
BEGIN
    DELETE FROM user_sessions 
    WHERE expires_at < NOW();
END //

CREATE EVENT cleanup_old_notifications
ON SCHEDULE EVERY 1 DAY  
DO
BEGIN
    DELETE FROM notifications 
    WHERE expires_at < NOW() OR 
          (expires_at IS NULL AND created_at < DATE_SUB(NOW(), INTERVAL 30 DAY));
END //

DELIMITER ;

-- Final verification
SELECT 'Database schema created successfully!' as status;
SHOW TABLES;

EOF

# Verify database schema creation
echo "Verifying database schema..."
mysql -u dashboard -p'Dashboard_Secure_Pass_2025!' dns_management -e "SHOW TABLES;"
mysql -u dashboard -p'Dashboard_Secure_Pass_2025!' dns_management -e "SELECT COUNT(*) as config_count FROM system_config;"
```

### Step 3.2: PowerDNS Database Integration

```bash
# Add tenant_id column to PowerDNS domains table for integration
mysql -u powerdns -p'PowerDNS_Secure_Pass_2025!' powerdns << 'EOF'
-- Add tenant integration to PowerDNS
ALTER TABLE domains ADD COLUMN tenant_id VARCHAR(64) DEFAULT NULL;
ALTER TABLE domains ADD INDEX idx_tenant_id (tenant_id);

-- Add additional metadata columns
ALTER TABLE domains ADD COLUMN created_by VARCHAR(64) DEFAULT NULL;
ALTER TABLE domains ADD COLUMN last_modified TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP;

-- Add tenant info to records table as well
ALTER TABLE records ADD COLUMN tenant_id VARCHAR(64) DEFAULT NULL;
ALTER TABLE records ADD INDEX idx_records_tenant (tenant_id);

-- Show updated schema
DESCRIBE domains;
DESCRIBE records;
EOF
```

### Step 3.3: Create Initial Tenant and Admin User

```bash
# Create sample tenants and admin users for testing
mysql -u dashboard -p'Dashboard_Secure_Pass_2025!' dns_management << 'EOF'
-- Insert sample tenants
CALL CreateTenant('demo-tenant-001', 'Demo Company Inc', 'admin@demo-company.com', 'premium');
CALL CreateTenant('test-tenant-001', 'Test Organization', 'test@testorg.com', 'basic');

-- Insert admin users (password: 'Admin@123' - change in production)
INSERT INTO tenant_users (tenant_id, username, email, password_hash, first_name, last_name, role, status, email_verified) VALUES 
('demo-tenant-001', 'admin', 'admin@demo-company.com', '$2b$12$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi', 'Demo', 'Admin', 'admin', 'active', TRUE),
('test-tenant-001', 'testuser', 'test@testorg.com', '$2b$12$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi', 'Test', 'User', 'admin', 'active', TRUE);

-- Verify creation
SELECT 'Sample tenants and users created successfully!' as status;
SELECT t.id, t.name, t.plan_type, tu.email, tu.role 
FROM tenants t 
JOIN tenant_users tu ON t.id = tu.tenant_id 
WHERE t.id IN ('demo-tenant-001', 'test-tenant-001');
EOF
```

---

## Phase 4: Flask Backend Implementation

### Step 4.1: Setup Python Environment

```bash
# Navigate to backend directory
cd /opt/dns-management/backend

# Install Python virtual environment
sudo apt install -y python3-venv
python3 -m venv venv
source venv/bin/activate

# Create requirements.txt with all dependencies
cat > requirements.txt << 'EOF'
Flask==2.3.3
Flask-SQLAlchemy==3.0.5
Flask-JWT-Extended==4.5.3
Flask-Bcrypt==1.0.1
Flask-CORS==4.0.0
Flask-Limiter==3.5.0
Flask-Mail==0.9.1
Flask-Migrate==4.0.5
PyMySQL==1.1.0
cryptography==41.0.4
requests==2.31.0
python-dotenv==1.0.0
gunicorn==21.2.0
redis==4.6.0
celery==5.3.1
marshmallow==3.20.1
webargs==8.3.0
python-dateutil==2.8.2
pyotp==2.9.0
qrcode==7.4.2
Pillow==10.0.0
email-validator==2.0.0
ipaddress==1.0.23
dnspython==2.4.2
geoip2==4.7.0
maxminddb==2.2.0
prometheus-client==0.17.1
structlog==23.1.0
EOF

# Install all dependencies
pip install -r requirements.txt

# Create comprehensive project structure
mkdir -p {models,routes,services,utils,migrations,tests,templates,static}
mkdir -p {config,logs,uploads}

# Create __init__.py files
touch models/__init__.py routes/__init__.py services/__init__.py utils/__init__.py tests/__init__.py
```

### Step 4.2: Create Configuration and Core Files

```bash
# Create configuration file
cat > config.py << 'EOF'
import os
from datetime import timedelta

class Config:
    """Base configuration class"""
    
    # Basic Flask configuration
    SECRET_KEY = os.environ.get('SECRET_KEY', 'dev-key-change-in-production')
    
    # Database configuration
    SQLALCHEMY_DATABASE_URI = os.environ.get('DATABASE_URL', 
        'mysql+pymysql://dashboard:Dashboard_Secure_Pass_2025!@localhost/dns_management')
    SQLALCHEMY_TRACK_MODIFICATIONS = False
    SQLALCHEMY_ENGINE_OPTIONS = {
        'pool_pre_ping': True,
        'pool_recycle': 3600,
        'pool_timeout': 20,
        'max_overflow': 0,
        'pool_size': 10
    }
    
    # JWT Configuration
    JWT_SECRET_KEY = os.environ.get('JWT_SECRET_KEY', 'jwt-secret-change-in-production')
    JWT_ACCESS_TOKEN_EXPIRES = timedelta(hours=24)
    JWT_REFRESH_TOKEN_EXPIRES = timedelta(days=30)
    JWT_BLACKLIST_ENABLED = True
    JWT_BLACKLIST_TOKEN_CHECKS = ['access', 'refresh']
    
    # PowerDNS Configuration
    POWERDNS_API_URL = os.environ.get('POWERDNS_API_URL', 'http://127.0.0.1:8081/api/v1')
    POWERDNS_API_KEY = os.environ.get('POWERDNS_API_KEY')
    
    # dnsdist Configuration
    DNSDIST_API_URL = os.environ.get('DNSDIST_API_URL', 'http://127.0.0.1:8083')
    DNSDIST_API_KEY = os.environ.get('DNSDIST_API_KEY')
    
    # Rate Limiting
    RATELIMIT_STORAGE_URL = os.environ.get('REDIS_URL', 'redis://localhost:6379/0')
    RATELIMIT_DEFAULT = "1000 per hour"
    RATELIMIT_HEADERS_ENABLED = True
    
    # CORS Configuration
    CORS_ORIGINS = os.environ.get('CORS_ORIGINS', 'http://localhost:3000,http://127.0.0.1:3000').split(',')
    
    # Mail Configuration
    MAIL_SERVER = os.environ.get('MAIL_SERVER', 'localhost')
    MAIL_PORT = int(os.environ.get('MAIL_PORT', '587'))
    MAIL_USE_TLS = os.environ.get('MAIL_USE_TLS', 'true').lower() in ['true', 'on', '1']
    MAIL_USERNAME = os.environ.get('MAIL_USERNAME')
    MAIL_PASSWORD = os.environ.get('MAIL_PASSWORD')
    MAIL_DEFAULT_SENDER = os.environ.get('MAIL_DEFAULT_SENDER', 'noreply@yourdomain.com')
    
    # File Upload Configuration
    MAX_CONTENT_LENGTH = 16 * 1024 * 1024  # 16MB max file size
    UPLOAD_FOLDER = os.path.join(os.path.dirname(os.path.abspath(__file__)), 'uploads')
    
    # Security Configuration
    WTF_CSRF_ENABLED = True
    WTF_CSRF_TIME_LIMIT = None
    SESSION_COOKIE_SECURE = True
    SESSION_COOKIE_HTTPONLY = True
    SESSION_COOKIE_SAMESITE = 'Lax'
    
    # Logging Configuration
    LOG_LEVEL = os.environ.get('LOG_LEVEL', 'INFO')
    LOG_FILE = os.environ.get('LOG_FILE', '/opt/dns-management/logs/api.log')
    
    # Celery Configuration (for background tasks)
    CELERY_BROKER_URL = os.environ.get('REDIS_URL', 'redis://localhost:6379/0')
    CELERY_RESULT_BACKEND = os.environ.get('REDIS_URL', 'redis://localhost:6379/0')
    
    # API Configuration
    API_TITLE = 'DNS Management API'
    API_VERSION = 'v1'
    OPENAPI_VERSION = '3.0.2'
    
    # Monitoring Configuration
    PROMETHEUS_METRICS = True
    METRICS_PORT = int(os.environ.get('METRICS_PORT', '9090'))

class DevelopmentConfig(Config):
    """Development configuration"""
    DEBUG = True
    TESTING = False
    SESSION_COOKIE_SECURE = False
    WTF_CSRF_ENABLED = False

class TestingConfig(Config):
    """Testing configuration"""
    TESTING = True
    DEBUG = True
    SQLALCHEMY_DATABASE_URI = 'sqlite:///:memory:'
    WTF_CSRF_ENABLED = False
    SESSION_COOKIE_SECURE = False

class ProductionConfig(Config):
    """Production configuration"""
    DEBUG = False
    TESTING = False
    
    # Enhanced security for production
    SESSION_COOKIE_SECURE = True
    PREFERRED_URL_SCHEME = 'https'
    
    # Production logging
    LOG_LEVEL = 'WARNING'

# Configuration mapping
config = {
    'development': DevelopmentConfig,
    'testing': TestingConfig,
    'production': ProductionConfig,
    'default': DevelopmentConfig
}
EOF

# Create extensions initialization file
cat > extensions.py << 'EOF'
from flask_sqlalchemy import SQLAlchemy
from flask_jwt_extended import JWTManager
from flask_bcrypt import Bcrypt
from flask_limiter import Limiter
from flask_limiter.util import get_remote_address
from flask_mail import Mail
from flask_migrate import Migrate
from flask_cors import CORS

# Initialize extensions
db = SQLAlchemy()
jwt = JWTManager()
bcrypt = Bcrypt()
limiter = Limiter(
    key_func=get_remote_address,
    default_limits=["1000 per hour"],
    headers_enabled=True
)
mail = Mail()
migrate = Migrate()
cors = CORS()

# Blacklist for JWT tokens
blacklisted_tokens = set()

@jwt.token_in_blocklist_loader
def check_if_token_revoked(jwt_header, jwt_payload):
    jti = jwt_payload['jti']
    return jti in blacklisted_tokens

def add_token_to_blacklist(jti):
    blacklisted_tokens.add(jti)
EOF
```

### Step 4.3: Create Models

```bash
# Create comprehensive models
cat > models/base.py << 'EOF'
from extensions import db
from datetime import datetime
import uuid

class BaseModel(db.Model):
    """Base model class with common fields"""
    __abstract__ = True
    
    id = db.Column(db.Integer, primary_key=True)
    created_at = db.Column(db.DateTime, default=datetime.utcnow)
    updated_at = db.Column(db.DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    
    def save(self):
        """Save the current instance"""
        db.session.add(self)
        db.session.commit()
        return self
    
    def delete(self):
        """Delete the current instance"""
        db.session.delete(self)
        db.session.commit()
    
    def to_dict(self):
        """Convert model to dictionary"""
        return {c.name: getattr(self, c.name) for c in self.__table__.columns}
    
    def update(self, **kwargs):
        """Update instance with keyword arguments"""
        for key, value in kwargs.items():
            if hasattr(self, key):
                setattr(self, key, value)
        self.updated_at = datetime.utcnow()
        db.session.commit()
        return self

class UUIDMixin:
    """Mixin for UUID primary keys"""
    id = db.Column(db.String(64), primary_key=True, default=lambda: str(uuid.uuid4()))
EOF

cat > models/tenant.py << 'EOF'
from extensions import db, bcrypt
from models.base import BaseModel, UUIDMixin
from datetime import datetime
import json
import secrets

class Tenant(UUIDMixin, BaseModel):
    __tablename__ = 'tenants'
    
    name = db.Column(db.String(255), nullable=False)
    contact_email = db.Column(db.String(255))
    contact_phone = db.Column(db.String(20))
    api_key = db.Column(db.String(255), unique=True, nullable=False)
    billing_email = db.Column(db.String(255))
    company_size = db.Column(db.Enum('startup', 'small', 'medium', 'large', 'enterprise'), default='small')
    industry = db.Column(db.String(100))
    status = db.Column(db.Enum('active', 'suspended', 'inactive', 'trial'), default='active')
    plan_type = db.Column(db.Enum('basic', 'premium', 'enterprise', 'custom'), default='basic')
    max_zones = db.Column(db.Integer, default=10)
    max_records_per_zone = db.Column(db.Integer, default=100)
    max_queries_per_month = db.Column(db.BigInteger, default=1000000)
    rate_limit_qps = db.Column(db.Integer, default=100)
    allowed_record_types = db.Column(db.JSON)
    settings = db.Column(db.JSON)
    billing_cycle = db.Column(db.Enum('monthly', 'yearly'), default='monthly')
    next_billing_date = db.Column(db.Date)
    trial_ends_at = db.Column(db.DateTime)
    
    # Relationships
    users = db.relationship('TenantUser', backref='tenant', lazy='dynamic', cascade='all, delete-orphan')
    zones = db.relationship('DNSZone', backref='tenant', lazy='dynamic', cascade='all, delete-orphan')
    
    def __init__(self, **kwargs):
        super().__init__(**kwargs)
        if not self.api_key:
            self.generate_api_key()
    
    def generate_api_key(self):
        """Generate a secure API key"""
        self.api_key = f"api_{secrets.token_urlsafe(32)}"
    
    def to_dict(self):
        data = super().to_dict()
        data.update({
            'user_count': self.users.count(),
            'zone_count': self.zones.count(),
            'is_trial': bool(self.trial_ends_at and self.trial_ends_at > datetime.utcnow())
        })
        # Don't expose API key in regular serialization
        data.pop('api_key', None)
        return data
    
    def get_usage_stats(self):
        """Get tenant usage statistics"""
        from models.dns import DNSRecord
        return {
            'zones_used': self.zones.filter_by(status='active').count(),
            'zones_limit': self.max_zones,
            'records_used': db.session.query(DNSRecord).join(DNSZone).filter(
                DNSZone.tenant_id == self.id,
                DNSRecord.disabled == False
            ).count(),
            'users_count': self.users.filter_by(status='active').count()
        }
    
    @classmethod
    def find_by_api_key(cls, api_key):
        """Find tenant by API key"""
        return cls.query.filter_by(api_key=api_key, status='active').first()

class TenantUser(BaseModel):
    __tablename__ = 'tenant_users'
    
    tenant_id = db.Column(db.String(64), db.ForeignKey('tenants.id'), nullable=False)
    username = db.Column(db.String(100), nullable=False)
    email = db.Column(db.String(255), nullable=False)
    password_hash = db.Column(db.String(255), nullable=False)
    first_name = db.Column(db.String(100))
    last_name = db.Column(db.String(100))
    role = db.Column(db.Enum('admin', 'editor', 'viewer', 'billing'), default='viewer')
    permissions = db.Column(db.JSON)
    last_login = db.Column(db.DateTime)
    login_count = db.Column(db.Integer, default=0)
    failed_login_attempts = db.Column(db.Integer, default=0)
    locked_until = db.Column(db.DateTime)
    password_changed_at = db.Column(db.DateTime, default=datetime.utcnow)
    two_factor_secret = db.Column(db.String(32))
    two_factor_enabled = db.Column(db.Boolean, default=False)
    status = db.Column(db.Enum('active', 'inactive', 'pending_verification'), default='active')
    email_verified = db.Column(db.Boolean, default=False)
    email_verification_token = db.Column(db.String(255))
    password_reset_token = db.Column(db.String(255))
    password_reset_expires = db.Column(db.DateTime)
    
    __table_args__ = (db.UniqueConstraint('tenant_id', 'email'),)
    
    def set_password(self, password):
        """Hash and set password"""
        self.password_hash = bcrypt.generate_password_hash(password).decode('utf-8')
        self.password_changed_at = datetime.utcnow()
    
    def check_password(self, password):
        """Check if password is correct"""
        return bcrypt.check_password_hash(self.password_hash, password)
    
    def is_locked(self):
        """Check if account is locked"""
        return self.locked_until and self.locked_until > datetime.utcnow()
    
    def lock_account(self, duration_minutes=30):
        """Lock account for specified duration"""
        from datetime import timedelta
        self.locked_until = datetime.utcnow() + timedelta(minutes=duration_minutes)
        self.save()
    
    def unlock_account(self):
        """Unlock account"""
        self.locked_until = None
        self.failed_login_attempts = 0
        self.save()
    
    def increment_failed_login(self):
        """Increment failed login attempts"""
        self.failed_login_attempts += 1
        if self.failed_login_attempts >= 5:  # Lock after 5 failed attempts
            self.lock_account()
        self.save()
    
    def successful_login(self):
        """Record successful login"""
        self.last_login = datetime.utcnow()
        self.login_count += 1
        self.failed_login_attempts = 0
        self.locked_until = None
        self.save()
    
    def has_permission(self, permission):
        """Check if user has specific permission"""
        if self.role == 'admin':
            return True
        
        if not self.permissions:
            return False
        
        return permission in self.permissions
    
    def get_full_name(self):
        """Get full name"""
        if self.first_name and self.last_name:
            return f"{self.first_name} {self.last_name}"
        return self.username
    
    def to_dict(self):
        data = super().to_dict()
        data.update({
            'full_name': self.get_full_name(),
            'is_locked': self.is_locked(),
            'tenant_name': self.tenant.name if self.tenant else None
        })
        # Remove sensitive fields
        for field in ['password_hash', 'two_factor_secret', 'email_verification_token', 'password_reset_token']:
            data.pop(field, None)
        return data
    
    @classmethod
    def find_by_email(cls, email, tenant_id=None):
        """Find user by email"""
        query = cls.query.filter_by(email=email.lower().strip())
        if tenant_id:
            query = query.filter_by(tenant_id=tenant_id)
        return query.first()
EOF

cat > models/dns.py << 'EOF'
from extensions import db
from models.base import BaseModel
from datetime import datetime

class DNSZone(BaseModel):
    __tablename__ = 'dns_zones'
    
    tenant_id = db.Column(db.String(64), db.ForeignKey('tenants.id'), nullable=False)
    name = db.Column(db.String(255), unique=True, nullable=False)
    type = db.Column(db.Enum('Master', 'Native', 'Slave', 'Forward'), default='Master')
    master_servers = db.Column(db.Text)
    account = db.Column(db.String(40))
    status = db.Column(db.Enum('active', 'inactive', 'pending', 'error'), default='active')
    last_check = db.Column(db.DateTime)
    last_error = db.Column(db.Text)
    serial_number = db.Column(db.BigInteger)
    refresh_interval = db.Column(db.Integer, default=10800)
    retry_interval = db.Column(db.Integer, default=3600)
    expire_interval = db.Column(db.Integer, default=604800)
    minimum_ttl = db.Column(db.Integer, default=86400)
    dnssec_enabled = db.Column(db.Boolean, default=False)
    dnssec_keys = db.Column(db.JSON)
    zone_template_id = db.Column(db.Integer, db.ForeignKey('zone_templates.id'))
    auto_ptr = db.Column(db.Boolean, default=False)
    
    # Relationships
    records = db.relationship('DNSRecord', backref='zone', lazy='dynamic', cascade='all, delete-orphan')
    
    def to_dict(self):
        data = super().to_dict()
        data.update({
            'record_count': self.records.count(),
            'active_records': self.records.filter_by(disabled=False).count(),
            'tenant_name': self.tenant.name if self.tenant else None
        })
        return data
    
    def get_soa_record(self):
        """Get SOA record for this zone"""
        return self.records.filter_by(type='SOA').first()
    
    def increment_serial(self):
        """Increment zone serial number"""
        if not self.serial_number:
            self.serial_number = int(datetime.utcnow().strftime('%Y%m%d01'))
        else:
            today = int(datetime.utcnow().strftime('%Y%m%d'))
            if self.serial_number < today * 100:
                self.serial_number = today * 100 + 1
            else:
                self.serial_number += 1
        self.save()
        
        # Update SOA record if exists
        soa = self.get_soa_record()
        if soa:
            # Parse SOA content and update serial
            parts = soa.content.split()
            if len(parts) >= 5:
                parts[2] = str(self.serial_number)
                soa.content = ' '.join(parts)
                soa.save()

class DNSRecord(BaseModel):
    __tablename__ = 'dns_records'
    
    zone_id = db.Column(db.Integer, db.ForeignKey('dns_zones.id'), nullable=False)
    tenant_id = db.Column(db.String(64), db.ForeignKey('tenants.id'), nullable=False)
    name = db.Column(db.String(255), nullable=False)
    type = db.Column(db.Enum('A', 'AAAA', 'CNAME', 'MX', 'NS', 'PTR', 'SRV', 'TXT', 'SOA', 'CAA', 'SSHFP', 'TLSA'), nullable=False)
    content = db.Column(db.Text, nullable=False)
    ttl = db.Column(db.Integer, default=3600, nullable=False)
    priority = db.Column(db.Integer)
    weight = db.Column(db.Integer)
    port = db.Column(db.Integer)
    target = db.Column(db.String(255))
    disabled = db.Column(db.Boolean, default=False)
    comment = db.Column(db.Text)
    created_by = db.Column(db.Integer, db.ForeignKey('tenant_users.id'))
    
    __table_args__ = (db.UniqueConstraint('zone_id', 'name', 'type'),)
    
    def to_dict(self):
        data = super().to_dict()
        data.update({
            'zone_name': self.zone.name if self.zone else None,
            'creator_name': self.creator.get_full_name() if self.creator else None
        })
        return data
    
    def validate_content(self):
        """Validate record content based on type"""
        import ipaddress
        import re
        
        if self.type == 'A':
            try:
                ipaddress.IPv4Address(self.content)
                return True
            except ValueError:
                return False
                
        elif self.type == 'AAAA':
            try:
                ipaddress.IPv6Address(self.content)
                return True
            except ValueError:
                return False
                
        elif self.type == 'CNAME':
            # CNAME should be a valid domain name
            pattern = r'^[a-zA-Z0-9]([a-zA-Z0-9\-]{0,61}[a-zA-Z0-9])?(\.[a-zA-Z0-9]([a-zA-Z0-9\-]{0,61}[a-zA-Z0-9])?)*\.?$'
            return bool(re.match(pattern, self.content))
            
        elif self.type == 'MX':
            # MX should be priority + hostname
            parts = self.content.split(' ', 1)
            if len(parts) != 2:
                return False
            try:
                int(parts[0])  # Priority should be integer
                return True
            except ValueError:
                return False
                
        # Add more validation as needed
        return True

class DNSDistConfig(BaseModel):
    __tablename__ = 'dnsdist_configs'
    
    tenant_id = db.Column(db.String(64), db.ForeignKey('tenants.id'), nullable=False)
    config_name = db.Column(db.String(100), nullable=False)
    config_type = db.Column(db.Enum('pool', 'rule', 'ratelimit', 'cache', 'acl', 'healthcheck'), nullable=False)
    config_data = db.Column(db.JSON, nullable=False)
    is_active = db.Column(db.Boolean, default=True)
    priority = db.Column(db.Integer, default=100)
    created_by = db.Column(db.Integer, db.ForeignKey('tenant_users.id'))
    applied_at = db.Column(db.DateTime)
    last_error = db.Column(db.Text)
    
    __table_args__ = (db.UniqueConstraint('tenant_id', 'config_name'),)
    
    def to_dict(self):
        data = super().to_dict()
        data.update({
            'tenant_name': self.tenant.name if self.tenant else None,
            'creator_name': self.creator.get_full_name() if self.creator else None
        })
        return data

class ZoneTemplate(BaseModel):
    __tablename__ = 'zone_templates'
    
    tenant_id = db.Column(db.String(64), db.ForeignKey('tenants.id'))
    name = db.Column(db.String(255), nullable=False)
    description = db.Column(db.Text)
    template_data = db.Column(db.JSON, nullable=False)
    is_public = db.Column(db.Boolean, default=False)
    category = db.Column(db.String(50), default='custom')
    created_by = db.Column(db.Integer, db.ForeignKey('tenant_users.id'))
    usage_count = db.Column(db.Integer, default=0)
    
    def to_dict(self):
        data = super().to_dict()
        data.update({
            'tenant_name': self.tenant.name if self.tenant else 'Public',
            'creator_name': self.creator.get_full_name() if self.creator else None
        })
        return data
    
    def increment_usage(self):
        """Increment usage count"""
        self.usage_count += 1
        self.save()

class DNSQueryStat(db.Model):
    __tablename__ = 'dns_query_stats'
    
    id = db.Column(db.BigInteger, primary_key=True)
    tenant_id = db.Column(db.String(64), db.ForeignKey('tenants.id'))
    zone_name = db.Column(db.String(255))
    query_type = db.Column(db.String(10), nullable=False)
    client_ip = db.Column(db.String(45), nullable=False)
    client_country = db.Column(db.String(2))
    response_code = db.Column(db.String(10), nullable=False)
    response_time_ms = db.Column(db.Integer, nullable=False)
    cache_hit = db.Column(db.Boolean, default=False)
    query_size = db.Column(db.Integer, default=0)
    response_size = db.Column(db.Integer, default=0)
    protocol = db.Column(db.Enum('udp', 'tcp', 'https', 'tls'), default='udp')
    query_timestamp = db.Column(db.DateTime, default=datetime.utcnow)
    
    def to_dict(self):
        return {c.name: getattr(self, c.name) for c in self.__table__.columns}

# Import relationship dependencies
from models.tenant import Tenant, TenantUser

# Define relationships
DNSRecord.creator = db.relationship('TenantUser', foreign_keys=[DNSRecord.created_by])
DNSDistConfig.creator = db.relationship('TenantUser', foreign_keys=[DNSDistConfig.created_by])
ZoneTemplate.creator = db.relationship('TenantUser', foreign_keys=[ZoneTemplate.created_by])
EOF

# Create models/__init__.py to import all models
cat > models/__init__.py << 'EOF'
from .base import BaseModel, UUIDMixin
from .tenant import Tenant, TenantUser
from .dns import DNSZone, DNSRecord, DNSDistConfig, ZoneTemplate, DNSQueryStat

__all__ = [
    'BaseModel', 'UUIDMixin',
    'Tenant', 'TenantUser', 
    'DNSZone', 'DNSRecord', 'DNSDistConfig', 'ZoneTemplate', 'DNSQueryStat'
]
EOF
```

This creates a comprehensive database schema and Flask backend foundation. The implementation continues with services, routes, and frontend components. Would you like me to continue with the remaining phases (5-10)?