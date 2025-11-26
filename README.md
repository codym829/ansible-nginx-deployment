# Ansible NGINX Deployment

This repository contains an Ansible playbook for automated NGINX web server deployment.

## Author
Cody Morris

## Description
This project automates the deployment of an NGINX web server with custom HTML content using Ansible.

## Files
- `inventory` - Defines target hosts for deployment
- `site.yml` - Main Ansible playbook with deployment tasks
- `files/index.html` - Custom HTML page to deploy

## Features
- Automated NGINX installation
- Custom index.html deployment
- Service management (start and enable NGINX)

## Usage

### Prerequisites
- Ansible installed on control machine
- SSH access to target server(s)
- Sudo privileges on target server(s)

### Running the Playbook
```bash
ansible-playbook -i inventory site.yml --ask-become-pass
```

### Testing
After deployment, visit `http://your_target_ip` in a web browser.

## Technologies
- Ansible
- NGINX
- Linux (Ubuntu/Debian)

## Date
November 25, 2025
