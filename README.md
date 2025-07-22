# Drupal 11 Automation Setup

## Initial Setup (New Droplet)

### Get the IP address of the current / old droplet

```bash
doctl compute droplet list --format ID,Name,PublicIPv4,Status
```

### Remove old IP from ~/.ssh/known_hosts

```bash
ssh-keygen -R <old IP>
```

#### Get the name and ID of the SSH key

```bash
doctl compute ssh-key list
```

### Destroy old VM

```bash
doctl compute droplet delete homedevbox-ghost
```

### Provision new VM

```bash
doctl compute droplet create homedevbox-drupal \
  --image ubuntu-22-04-x64 \
  --size s-1vcpu-2gb \
  --region fra1 \
  --ssh-keys 36:d2:d8:a4:72:45:62:7c:75:3c:f4:b8:d5:a8:43:dd \
  --wait
```

#### Check provisioned VM to get the new IP address

```bash
doctl compute droplet list --format ID,Name,PublicIPv4,Status
```

### Add new IP to ~/.ssh/config

```bash
sed -i '' 's/<old IP>/<new IP>/' ~/.ssh/config
```

```bash
Host do-droplet
    HostName <new IP>  
    User akora
    IdentityFile ~/.ssh/do-droplet-key
```

### Update inventory with new IP

```bash
[droplets]
do-droplet ansible_host=<new IP> ansible_python_interpreter=/usr/bin/python3 ansible_ssh_private_key_file=~/.ssh/do-droplet-key

```

---

## 🚀 PHASE 1: Fresh Installation (Root Access)

> **Note**: These commands connect as `root` user for initial setup

## Test Connection

```bash
ansible all -i inventory -m ping --private-key ~/.ssh/do-droplet-key
```

## Full Deployment Sequence

### 1. Baseline Setup (User + System)

```bash
ansible-playbook -i inventory playbooks/baseline.yml --private-key ~/.ssh/do-droplet-key
```

### 2. Install MySQL Database

```bash
ansible-playbook -i inventory playbooks/mysql.yml --private-key ~/.ssh/do-droplet-key
```

### 3. Install PHP 8.3 Stack

```bash
ansible-playbook -i inventory playbooks/php.yml --private-key ~/.ssh/do-droplet-key
```

### 4. Install Nginx Web Server

```bash
ansible-playbook -i inventory playbooks/nginx.yml --private-key ~/.ssh/do-droplet-key
```

### 5. Install Drupal 11

```bash
ansible-playbook -i inventory playbooks/drupal.yml --private-key ~/.ssh/do-droplet-key
```

### 6. Configure Firewall Security

```bash
ansible-playbook -i inventory playbooks/firewall.yml --private-key ~/.ssh/do-droplet-key
```

### 7. Harden SSH Security (⚠️ FINAL STEP)

```bash
ansible-playbook -i inventory playbooks/ssh-security.yml --private-key ~/.ssh/do-droplet-key
```

> **⚠️ WARNING**: After SSH hardening, root login is disabled. Use Phase 2 commands below.

---

## 🔒 PHASE 2: Post-Hardening Operations (User Access)

> **Note**: After SSH hardening, all commands must use `-u akora` (root login disabled)

## Test Connection (Post-Hardening)

```bash
ansible all -i inventory -m ping --private-key ~/.ssh/do-droplet-key -u akora
```

## Site Management Commands

### Get Drupal Status

```bash
ansible all -i inventory -m shell -a "/var/www/drupal/vendor/bin/drush status" --private-key ~/.ssh/do-droplet-key -u akora
```

### Clear Drupal Cache

```bash
ansible all -i inventory -m shell -a "cd /var/www/drupal && vendor/bin/drush cache:rebuild" --private-key ~/.ssh/do-droplet-key -u akora
```

### List Installed Modules

```bash
ansible all -i inventory -m shell -a "cd /var/www/drupal && vendor/bin/drush pm:list --type=module" --private-key ~/.ssh/do-droplet-key -u akora
```

### List Installed Themes

```bash
ansible all -i inventory -m shell -a "cd /var/www/drupal && vendor/bin/drush pm:list --type=theme" --private-key ~/.ssh/do-droplet-key -u akora
```

## Module Management

### Install a Module (e.g., Pathauto)

```bash
# Download via Composer (requires file ownership)
ansible all -i inventory -m shell -a "cd /var/www/drupal && composer require drupal/pathauto" --private-key ~/.ssh/do-droplet-key -u akora --become-user akora

# Enable via Drush
ansible all -i inventory -m shell -a "cd /var/www/drupal && vendor/bin/drush pm:install pathauto -y" --private-key ~/.ssh/do-droplet-key -u akora
```

### Install Popular Modules

```bash
# Admin Toolbar (Enhanced admin navigation)
ansible all -i inventory -m shell -a "cd /var/www/drupal && composer require drupal/admin_toolbar" --private-key ~/.ssh/do-droplet-key -u akora --become-user akora
ansible all -i inventory -m shell -a "cd /var/www/drupal && vendor/bin/drush pm:install admin_toolbar admin_toolbar_tools -y" --private-key ~/.ssh/do-droplet-key -u akora

# Token (Provides token replacement functionality)
ansible all -i inventory -m shell -a "cd /var/www/drupal && composer require drupal/token" --private-key ~/.ssh/do-droplet-key -u akora --become-user akora
ansible all -i inventory -m shell -a "cd /var/www/drupal && vendor/bin/drush pm:install token -y" --private-key ~/.ssh/do-droplet-key -u akora

# Devel (Development tools)
ansible all -i inventory -m shell -a "cd /var/www/drupal && composer require drupal/devel" --private-key ~/.ssh/do-droplet-key -u akora --become-user akora
ansible all -i inventory -m shell -a "cd /var/www/drupal && vendor/bin/drush pm:install devel -y" --private-key ~/.ssh/do-droplet-key -u akora
```

## Theme Management

### Install a Theme (e.g., Bootstrap)

```bash
# Download via Composer
ansible all -i inventory -m shell -a "cd /var/www/drupal && composer require drupal/bootstrap" --private-key ~/.ssh/do-droplet-key -u akora --become-user akora

# Enable theme
ansible all -i inventory -m shell -a "cd /var/www/drupal && vendor/bin/drush theme:enable bootstrap -y" --private-key ~/.ssh/do-droplet-key -u akora

# Set as default theme (optional)
ansible all -i inventory -m shell -a "cd /var/www/drupal && vendor/bin/drush config:set system.theme default bootstrap -y" --private-key ~/.ssh/do-droplet-key -u akora
```

## Security Enhancements

### Security Measures (Already Implemented)

#### VM Level Security

- ✅ **SSH Key Authentication**: Password authentication disabled *(VM level)*
- ✅ **Firewall Protection**: UFW configured with minimal open ports *(VM level)*
- ✅ **Domain-Only Access**: IP access blocked, redirects to domain *(VM level - Nginx)*

#### Drupal Level Security

- ✅ **Strong Password Policy**: Login Security module enforces complexity *(Drupal level)*
- ✅ **Failed Login Protection**: Login Security blocks brute force attempts *(Drupal level)*
- ✅ **Auto Logout**: Automated Logout module for idle sessions *(Drupal level)*
- ✅ **Security Headers**: SecKit module adds XSS/CSRF protection *(Drupal level)*
- ✅ **Update Monitoring**: Update Status module tracks security patches *(Drupal level)*

#### External Service Security

- ✅ **HTTPS Termination**: Cloudflare provides SSL/TLS encryption *(External service)*

#### Additional Security Recommendations

1. **Strong Admin Password**: Use a password manager with 20+ character passwords
2. **Limited Admin Access**: Only log in when necessary, log out immediately
3. **Regular Updates**: Monitor and apply security updates promptly
4. **Access Logs**: Monitor `/var/log/nginx/drupal_access.log` for suspicious activity
5. **Backup Strategy**: Regular automated backups of database and files

## System Maintenance

### Update Drupal Core

```bash
ansible all -i inventory -m shell -a "cd /var/www/drupal && composer update drupal/core-recommended --with-dependencies" --private-key ~/.ssh/do-droplet-key -u akora --become-user akora
ansible all -i inventory -m shell -a "cd /var/www/drupal && vendor/bin/drush updatedb -y" --private-key ~/.ssh/do-droplet-key -u akora
ansible all -i inventory -m shell -a "cd /var/www/drupal && vendor/bin/drush cache:rebuild" --private-key ~/.ssh/do-droplet-key -u akora
```

### Database Backup

```bash
ansible all -i inventory -m shell -a "cd /var/www/drupal && vendor/bin/drush sql:dump --gzip --result-file=/tmp/drupal-backup-$(date +%Y%m%d-%H%M%S).sql.gz" --private-key ~/.ssh/do-droplet-key -u akora
```

---

## 📋 Command Pattern Summary

**Phase 1 (Fresh Install)**: `ansible-playbook ... --private-key ~/.ssh/do-droplet-key`

**Phase 2 (Post-Hardening)**: `ansible ... --private-key ~/.ssh/do-droplet-key -u akora`

**For Composer operations**: `ansible ... --private-key ~/.ssh/do-droplet-key -u akora --become-user akora`

### ⚠️ Critical Composer Note

**Problem**: Using only `-u akora` causes Composer to run as root, triggering "Do not run Composer as root" warnings that cause commands to hang waiting for user input.

**Solution**: Always use `--become-user akora` for Composer commands to ensure proper user context and prevent hanging.

**Example**:

```bash
# ❌ WRONG - Will hang
ansible ... -u akora -m shell -a "composer require drupal/module"

# ✅ CORRECT - Works properly  
ansible ... -u akora --become-user akora -m shell -a "composer require drupal/module"
```
