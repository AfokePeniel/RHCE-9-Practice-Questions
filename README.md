# RHCE 9 Practice Questions - Ansible Automation

This repository contains Ansible playbooks and configurations for Red Hat Certified Engineer (RHCE) 9 exam preparation and practice scenarios.

## 📁 Repository Structure

### Core Configuration Files
- `ansible.cfg` - Ansible configuration file
- `inventory` - Static inventory file
- `hosts.yml` - Dynamic inventory configuration
- `vault.yml` - Ansible Vault encrypted variables (contains sensitive data)

### Playbooks by Category

#### System Administration
- `users.yml` - User and group management playbook
- `packages.yml` - Package installation and management
- `crontab.yml` - Cron job configuration
- `timesync.yml` - Time synchronization setup
- `selinux.yml` - SELinux configuration

#### Web Services
- `webcontent.yml` - Web content deployment and configuration
- `apache_role.yml` - Apache web server role configuration
- `repo.yml` - Repository configuration

#### System Monitoring & Reporting
- `hwreport.yml` - Hardware reporting playbook
- `hwreport.txt` - Hardware report output
- `issue.yml` - System issue file configuration

#### Storage Management
- `lv.yml` - Logical volume management

#### Security & Authentication
- `solaris.yml` - Solaris system configuration (encrypted)
- `solaris.txt` - Solaris configuration reference

#### Templates & Dynamic Content
- `motd.yml` - Message of the day configuration
- `motd.j2` - Jinja2 template for MOTD
- `myhosts.j2` - Dynamic host configuration template

#### Role Management
- `roles.yml` - Role installation and management
- `roles/` - Directory containing custom Ansible roles
- `mycollection/` - Custom Ansible collection

#### Data Files
- `user_list.yml` - User data for user management playbooks
- `secret.txt` - Secret data file

## 🚀 Getting Started

### Prerequisites
- Ansible 2.9 or later
- Red Hat Enterprise Linux 9 or compatible system
- SSH access to target hosts

### Basic Usage

1. **Configure your inventory:**
   ```bash
   # Edit the inventory file with your target hosts
   vim inventory
   ```

2. **Run a playbook:**
   ```bash
   ansible-playbook playbook_name.yml
   ```

3. **Run with vault (for encrypted playbooks):**
   ```bash
   ansible-playbook --ask-vault-pass playbook_name.yml
   ```

### Common Commands

```bash
# Test connectivity to all hosts
ansible all -m ping

# Run a specific playbook
ansible-playbook users.yml

# Run with verbose output
ansible-playbook -v users.yml

# Run with vault password
ansible-playbook --ask-vault-pass solaris.yml
```

## 🔐 Security Notes

- `vault.yml` and `solaris.yml` are encrypted with Ansible Vault
- Use `ansible-vault` commands to edit encrypted files
- Never commit unencrypted sensitive data

## 📚 RHCE Exam Topics Covered

This repository demonstrates practical examples of:

- **Ansible Playbooks** - Task automation and configuration management
- **Inventory Management** - Static and dynamic inventory handling
- **Variables and Facts** - Using variables, facts, and vaults
- **Templates** - Jinja2 templating for dynamic content
- **Roles** - Modular playbook organization
- **Collections** - Custom Ansible collections
- **System Administration** - User management, package installation, service configuration
- **Web Services** - Apache configuration and web content deployment
- **Security** - SELinux, encrypted variables, secure file handling
- **Storage** - Logical volume management
- **Monitoring** - System reporting and logging

## 🛠️ Customization

1. **Update inventory:** Modify `inventory` or `hosts.yml` with your target systems
2. **Adjust variables:** Edit variable files or use `--extra-vars` for runtime overrides
3. **Create roles:** Use the `roles/` directory for reusable playbook components
4. **Add collections:** Extend functionality with custom collections in `mycollection/`

## 📖 Learning Resources

- [Ansible Documentation](https://docs.ansible.com/)
- [Red Hat Ansible Automation Platform](https://www.redhat.com/en/technologies/management/ansible)
- [RHCE Exam Objectives](https://www.redhat.com/en/services/training/ex294-red-hat-certified-engineer-rhce-exam-red-hat-enterprise-linux-8)

## 📄 License

This repository is for educational purposes and RHCE exam preparation.

---

**Note:** This repository contains practice materials for RHCE 9 exam preparation. Always test playbooks in a safe environment before running on production systems.
