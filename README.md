# Broadcast-Engineering-Home-Lab
Building a professional broadcast engineering home lab using Linux, VMware, networking, and streaming technologies.
# Broadcast Engineering Home Lab

## Project Goal

To build a professional broadcast engineering lab using virtual machines, Linux, networking, and streaming technologies.

## Technologies Used

- Ubuntu Server
- VMware Workstation Pro
- Nginx
- Linux
- Networking
- FFmpeg
- OBS Studio
- Wireshark

---

# Day 1

## Objectives

- Install Ubuntu Server
- Configure VMware networking
- Troubleshoot DHCP
- Install Nginx
- Verify network connectivity

## Problems That Came up

### DHCP Issue

The virtual machine was not receiving an IPv4 address.

###  The Solution

Enabled DHCP in Netplan:

```yaml
dhcp4: true