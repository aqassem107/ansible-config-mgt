# Project 11: Ansible Automation

## Overview

This project demonstrates infrastructure automation and configuration management using Ansible.

Ansible runs from a centralized control node and manages the Linux servers used in the previous DevOps projects.

## Architecture

The Ansible control node runs on the Jenkins Ubuntu server.

Managed servers:
- NFS Server
- Web Servers
- Database Server
- Load Balancer

## Repository Structure

- `inventory/` - Ansible inventory files.
- `playbooks/` - Ansible playbooks.

## Automation

The `common.yml` playbook updates the package repositories and ensures Wireshark is installed at the latest available version on the managed servers.

## Execution

```bash
ansible-playbook -i inventory/dev.yml playbooks/common.yml
```
Test Webhook Integration
