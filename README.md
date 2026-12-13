# Class 1 – AWS Account and EC2 Setup

## Overview
This practical covers the initial setup and verification of an AWS EC2 environment. An existing Ubuntu EC2 instance was used to establish an SSH connection and inspect the server's system information.

## AWS Environment

| Component | Details |
|---|---|
| Cloud Provider | Amazon Web Services (AWS) |
| AWS Service | EC2 |
| Instance Type | t3.micro |
| Operating System | Ubuntu 26.04.1 LTS |
| Architecture | x86-64 |
| Hostname | ip-172-31-18-21 |
| Login User | ubuntu |

## Connecting to the EC2 Instance

The instance was accessed remotely through SSH using the Ubuntu user account.

## System Verification

The following Linux commands were executed to verify the server environment:

```bash
whoami
hostname
hostnamectl
pwd
date
uname -a
cat /etc/os-release
```

## Results

- Successfully accessed the EC2 instance through SSH.
- Verified the current Linux user as `ubuntu`.
- Retrieved the instance hostname.
- Confirmed the operating system as Ubuntu 26.04.1 LTS.
- Identified the Linux kernel version as `7.0.0-1021-aws`.
- Confirmed the system architecture as x86-64.
- Verified the current working directory as `/home/ubuntu`.

## Evidence

The repository should include screenshots demonstrating:

1. AWS EC2 dashboard showing the instance in the Running state.
2. SSH terminal showing successful access and system information.

## Conclusion

This practical provided hands-on experience with AWS EC2 and remote server access. It also demonstrated how to verify the operating system, system architecture, hostname, and other essential server details using Linux commands.
