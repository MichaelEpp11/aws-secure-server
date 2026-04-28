# AWS Secure Server (Cloud Security Project)

## Overview
Deployed and secured an Ubuntu EC2 instance using AWS and Linux security best practices.

## Security Implementations
- Restricted SSH access using AWS Security Groups
- Disabled root login
- Disabled password authentication
- Enabled UFW firewall
- Installed and configured Fail2Ban for intrusion prevention

## Tools Used
- AWS EC2
- Ubuntu Linux
- SSH
- UFW
- Fail2Ban

## Key Commands Used
- sudo ufw enable
- sudo systemctl restart ssh
- sudo systemctl enable fail2ban

## What I Learned
- How to secure cloud infrastructure
- How SSH hardening reduces attack surface
- How Fail2Ban prevents brute-force attacks
