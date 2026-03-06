# 🐘 Ansible PostgreSQL Automation Project

A complete project to install, configure, manage, and back up PostgreSQL
using Ansible — across one or many servers.

---

## 📁 Project Structure

```
ansible-postgres-project/
├── ansible.cfg                        # Ansible config (inventory, ssh, logging)
├── inventory/
│   └── hosts.ini                      # Your server IP addresses and groups
├── group_vars/
│   ├── db_servers.yml                 # Variables for all DB servers
│   └── vault.yml                      # Encrypted secrets (passwords)
├── roles/
│   └── postgresql/
│       ├── defaults/main.yml          # Default variable values
│       ├── tasks/
│       │   ├── main.yml               # Imports all task files
│       │   ├── install.yml            # Install PostgreSQL
│       │   ├── configure.yml          # Deploy config files
│       │   ├── databases.yml          # Create databases
│       │   ├── users.yml              # Create users & set privileges
│       │   └── backup.yml             # Setup backup scripts & cron
│       ├── handlers/
│       │   └── main.yml               # Restart/reload PostgreSQL
│       └── templates/
│           ├── postgresql.conf.j2     # Main PG config (tunable)
│           ├── pg_hba.conf.j2         # Access control config
│           └── pg_backup.sh.j2        # Backup shell script
├── playbooks/
│   ├── site.yml                       # Full setup (run everything)
│   ├── install.yml                    # Only install PostgreSQL
│   ├── backup.yml                     # Run backup now
│   └── create_user.yml                # Create a user on demand
└── scripts/                           # Optional helper shell scripts
```

---

## 🛠️ Step-by-Step Commands to Create This Project

### 1. Create the folder structure
```bash
mkdir ansible-postgres-project
cd ansible-postgres-project

mkdir -p inventory
mkdir -p group_vars
mkdir -p roles/postgresql/tasks
mkdir -p roles/postgresql/handlers
mkdir -p roles/postgresql/defaults
mkdir -p roles/postgresql/templates
mkdir -p roles/postgresql/vars
mkdir -p playbooks
mkdir -p scripts
```

### 2. Create config files
```bash
touch ansible.cfg
touch inventory/hosts.ini
touch group_vars/db_servers.yml
touch group_vars/vault.yml
```

### 3. Create role files
```bash
touch roles/postgresql/defaults/main.yml
touch roles/postgresql/handlers/main.yml
touch roles/postgresql/tasks/main.yml
touch roles/postgresql/tasks/install.yml
touch roles/postgresql/tasks/configure.yml
touch roles/postgresql/tasks/databases.yml
touch roles/postgresql/tasks/users.yml
touch roles/postgresql/tasks/backup.yml
```

### 4. Create templates
```bash
touch roles/postgresql/templates/postgresql.conf.j2
touch roles/postgresql/templates/pg_hba.conf.j2
touch roles/postgresql/templates/pg_backup.sh.j2
```

### 5. Create playbooks
```bash
touch playbooks/site.yml
touch playbooks/install.yml
touch playbooks/backup.yml
touch playbooks/create_user.yml
```

---

## 🔐 Encrypting Secrets with Ansible Vault

```bash
# Create encrypted vault file
ansible-vault create group_vars/vault.yml

# Edit encrypted vault file
ansible-vault edit group_vars/vault.yml

# Encrypt an existing file
ansible-vault encrypt group_vars/vault.yml

# View encrypted file
ansible-vault view group_vars/vault.yml
```

---

## 🚀 Running Playbooks

### Install the Ansible PostgreSQL collection first
```bash
ansible-galaxy collection install community.postgresql
```

### Test connection to your servers
```bash
ansible all -m ping
```

### Full setup (install + configure + users + backup)
```bash
ansible-playbook playbooks/site.yml --ask-vault-pass
```

### Only install PostgreSQL
```bash
ansible-playbook playbooks/site.yml --tags install
```

### Only configure (after install)
```bash
ansible-playbook playbooks/site.yml --tags configure
```

### Only create databases
```bash
ansible-playbook playbooks/site.yml --tags databases
```

### Only create users
```bash
ansible-playbook playbooks/site.yml --tags users
```

### Run a backup right now
```bash
ansible-playbook playbooks/backup.yml
```

### Create a new user on demand
```bash
ansible-playbook playbooks/create_user.yml \
  -e "db_user=john db_pass=secret123 db_name=appdb"
```

### Dry run (check what WOULD change — nothing actually runs)
```bash
ansible-playbook playbooks/site.yml --check --ask-vault-pass
```

### Run with verbose output (for debugging)
```bash
ansible-playbook playbooks/site.yml -v --ask-vault-pass
```

---

## 📋 What This Project Does

| Task | Where it's handled |
|---|---|
| Install PostgreSQL 15 | `tasks/install.yml` |
| Add official PG APT repo | `tasks/install.yml` |
| Deploy postgresql.conf | `tasks/configure.yml` + `templates/postgresql.conf.j2` |
| Deploy pg_hba.conf | `tasks/configure.yml` + `templates/pg_hba.conf.j2` |
| Create databases | `tasks/databases.yml` |
| Create users & grant privileges | `tasks/users.yml` |
| Schedule nightly backups | `tasks/backup.yml` |
| Auto-restart on config change | `handlers/main.yml` |

---

## 💡 Tips

- Always run `--check` first before applying changes to production
- Use `ansible-vault` to encrypt all passwords — never store them in plain text
- Use `tags` to run only specific parts of the playbook
- Add more servers to `inventory/hosts.ini` to scale instantly
