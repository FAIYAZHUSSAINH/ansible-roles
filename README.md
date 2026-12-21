# Ansible Roles

Reusable Ansible roles for configuring Ubuntu servers on Google Cloud Platform.

## Roles

- nginx — Installs and configures the Nginx web server.
- disk_partitioning — Configures LVM storage, an ext4 filesystem and persistent mounting.
- mongodb — Installs and configures MongoDB on Ubuntu 24.04 LTS.

## Requirements

- Ansible
- SSH connectivity to managed nodes
- Sudo privileges on managed nodes

## Install dependencies

```bash
ansible-galaxy collection install -r requirements.yml
```

## Inventory

Configure the managed nodes in `inventory/hosts.yml`.

The roles are executed using the separate ansible-playbooks repository.