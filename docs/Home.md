## Pre-requisites

Before you begin, please ensure you have completed the following setup steps:


### Networking

- **VLAN Configuration**: Ensure that your network VLANs are properly configured. This may involve setting up VLAN tags on your switches and ensuring that your devices are connected to the correct VLANs.
- **IP Addressing**: Assign static IP addresses to your devices as needed. Ensure that all devices can communicate with each other over the network.
- **Firewall Rules**: Configure firewall rules to allow necessary traffic between devices. This may include opening specific ports or allowing certain protocols.

### SSH Key Generation



# Setup Guide

This guide will walk you through the process of setting up the environment for our Ansible-powered secure Docker Compose infrastructure.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [SSH Key Generation](#ssh-key-generation)
3. [Proxmox VM Template Creation](#proxmox-vm-template-creation)
4. [Proxmox Provisioning (Under Development)](#proxmox-provisioning)
5. [VM Deployment](#vm-deployment)
6. [Service Configuration](#service-configuration)

## Prerequisites

Before you begin, ensure you have the following:

- A Proxmox server up and running
- Ansible installed on your local machine
- Basic knowledge of Ansible, Docker, and networking

## SSH Key Generation

For secure access to your VMs, you'll need to generate SSH keys. We recommend using a YubiKey for added security.

[View SSH Key Generation Guide](SSH-Key-Generation-Guide)

## Proxmox VM Template Creation

Create an Ubuntu Server VM template that will serve as the base for all your VMs.

[View Proxmox VM Template Creation Guide](Proxmox-VM-Template-Creation-Guide)

## Proxmox Provisioning

**Note: This section is under development and is not necessary for the current setup.**

In the future, this section will cover the use of our custom Proxmox provisioning Ansible role to set up SSH ports, SSH keys, and other initial configurations.

[View Proxmox Provisioning Guide (Under Development)](proxmox_provisioning.md)

## VM Deployment

Deploy the VMs using the template created earlier and configure them for your specific needs.

[View VM Deployment Guide](vm_deployment.md)

## Service Configuration

Configure the various services (Traefik, CrowdSec, Loki, etc.) on each VM.

[View Service Configuration Guide](service_configuration.md)
