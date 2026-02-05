# Bastion Host Initial Setup using Ansible

## Problem Statement
In real-world environments, newly created servers require a standard baseline configuration.
Manual setup is error-prone and not scalable.

This project demonstrates how to use Ansible to automate the initial setup of a bastion host.

## Tools Used
- Ansible
- Ubuntu Linux
- SSH
- Git

## What This Project Does
- Installs essential packages:
  - Git
  - Curl
  - Vim
- Uses Ansible playbook for repeatable server configuration
- Can be reused for any new server

## How to Run
```bash
ansible-playbook -i inventory.ini setup.yml

