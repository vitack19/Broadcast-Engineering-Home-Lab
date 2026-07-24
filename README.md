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

## Steps Achieved 
- Part 1: Build Ubuntu
. Install WMWARE Workstaton Pro
. Install Ubuntu Server
. Configure the VM
. Fix the DHCP/Netplan issue
. Get Internet Access
. Install Nginx
. Verify the Nginx webpage

## Problems That Came up

### DHCP Issue

The virtual machine was not receiving an IPv4 address.

###  The Solution

Enabled DHCP in Netplan:

```yaml
dhcp4: true


DAY 3 - dOCKER rtmp Streaming Server

## Objectve
Deploy a containeraised RTMP streaming server using Docker and Nginx.

##The Tasks I copleted
- Installed Docker Compose
- Created a docker-compose.yml
- Deployed an Nginx RTMP server in Docker
- Verified the container was running
- Configured OBS Studio to stream via RTMP
- Successfully streamed from OBS to the Ubuntu Server

#Tools used
- Ubuntu Server 
- VMware Workstation Pro
- Docker
- Docker Compose
- Nginx RTMP
- OBS Studio
- Git and GitHub

##Skills I have learned
-dOCKER cONTAINER Deployment
- Docker Compose
- Port Mapping
- RTMP streaming
- Linux troubleshooting
- Broadcast Streaming workflow

