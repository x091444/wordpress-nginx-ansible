cat > README.md <<'EOF'
# RHEL WordPress Deployment Automation using Ansible

## Project Overview

This project automates the complete deployment of a production-ready WordPress website on Red Hat Enterprise Linux 10 using Ansible.

The automation provisions the complete web stack, configures security settings, deploys WordPress, creates the database, manages SELinux policies, enables SFTP access, installs phpMyAdmin, and generates SSL certificates using Let's Encrypt.

The goal of this project is to demonstrate Infrastructure Automation, Linux Administration, Configuration Management, and DevOps practices.

---

# Architecture


Developer
|
|
GitHub Repository
|
|
Ansible Controller
|
|
RHEL 10 Server
|
|
+-------------+
| |
Nginx MariaDB
|
PHP-FPM
|
WordPress
|
Let's Encrypt SSL


---

# Technology Stack

- Red Hat Enterprise Linux 10.2
- Ansible
- Nginx
- PHP-FPM
- MariaDB
- WordPress
- phpMyAdmin
- SELinux
- Certbot
- Let's Encrypt
- SFTP

---

# Features

## Automated Package Installation

Installs:

- Nginx
- MariaDB
- PHP
- PHP-FPM
- PHP extensions
- Required Linux utilities

---

## WordPress Deployment

Automatically performs:

- WordPress download
- Extraction
- Deployment
- Database configuration
- wp-config.php generation
- File permissions configuration

---

## Database Automation

Creates:

- WordPress database
- Database user
- Database privileges

MariaDB hardening:

- Removes anonymous users
- Removes test database
- Removes remote root access
- Flushes privileges

---

## SELinux Configuration

Supports SELinux enforcing mode.

Configured contexts:


httpd_sys_content_t


Website content:


/home/webuser/wordpress/public


Writable WordPress directory:


wp-content/


using:


httpd_sys_rw_content_t


---

## Nginx Virtual Host

Creates:


/etc/nginx/conf.d/wordpress.conf


Includes:

- Domain-based virtual hosting
- PHP-FPM integration
- WordPress URL rewriting
- phpMyAdmin configuration

---

## phpMyAdmin Deployment

Automatically:

- Downloads phpMyAdmin
- Extracts files
- Deploys into website root
- Configures SELinux context

Access:


https://domain.com/phpmyadmin


---

## SSL Certificate Automation

Uses Certbot to:

- Install SSL packages
- Request Let's Encrypt certificate
- Configure Nginx HTTPS
- Redirect HTTP to HTTPS

---

# Project Structure


rhel-wordpress-automation/

├── README.md
├── ansible.cfg
├── inventory
├── website.yml
├── variables.yml.example
├── requirements.yml
├── .gitignore
└── screenshots/


---

# Requirements

Install required Ansible collections:

```bash
ansible-galaxy collection install -r requirements.yml
Configuration

Create variables file:

cp variables.yml.example variables.yml

Update:

domain_name:
website_user:
db_name:
db_user:
db_password:
Deployment

Syntax check:

ansible-playbook website.yml --syntax-check

Deploy:

ansible-playbook website.yml
Successful Deployment Provides

✅ Nginx Web Server
✅ PHP-FPM Processing
✅ MariaDB Database
✅ WordPress Website
✅ phpMyAdmin
✅ SELinux Configuration
✅ SFTP Access
✅ HTTPS SSL Certificate

Security Implementation

Implemented:

SELinux enforcing support
SFTP chroot isolation
MariaDB hardening
HTTPS encryption
Secret exclusion from Git
Screenshots

Add screenshots:

screenshots/

├── ansible-success.png
├── wordpress-working.png
├── ssl-certificate.png
└── phpmyadmin.png
Author
Binson Joseph

Cloud & DevOps Engineer Enthusiast

Skills:

Linux Administration
AWS Cloud
Ansible
Docker
CI/CD
Infrastructure Automation
