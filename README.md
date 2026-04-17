# Pi-hole-DNS-Ads-Blocking-Home-Lab
Deployed and managed a Pi-hole DNS server on Raspberry Pi 1GB for ad blocking, privacy, and home lab networking practice.
# Pi-hole DNS Home Lab

## Overview

Built and deployed a Pi-hole DNS server on a Raspberry Pi 1GB to provide network-wide ad blocking, improve privacy, and gain hands-on experience with Linux system administration and networking.

## Skills Demonstrated

* Linux command line administration
* DNS configuration
* Network troubleshooting
* Router administration
* DHCP reservations
* Raspberry Pi deployment
* Home lab management
* Cybersecurity fundamentals
* Self-hosted services

## Hardware Used

* Raspberry Pi 1GB
* MicroSD card
* Home router
* Ethernet connection

## Software Used

* Pi-hole
* Raspberry Pi OS
* SSH

## Installation Steps

### 1. Installed Raspberry Pi OS

Flashed Raspberry Pi OS to the microSD card and booted the Raspberry Pi.

### 2. Updated the System

```bash
sudo apt update && sudo apt upgrade -y
```

### 3. Installed Pi-hole

```bash
curl -sSL https://install.pi-hole.net | bash
```

### 4. Configured Reserved IP Address

Set a DHCP reservation in the ISP router so the Raspberry Pi always receives the same local IP address. This ensures reliable DNS service.

### 5. Updated Router DNS Settings

Configured the router LAN DNS settings to point connected devices to the Pi-hole server.

### 6. Verified Operation

Opened the Pi-hole admin dashboard and confirmed DNS traffic was being filtered correctly.

### 7. Ongoing Maintenance

Regularly updated the operating system and Pi-hole for security, performance, and stability.

## Key Tasks Completed

* Installed and configured Pi-hole
* Configured DHCP reservation on router
* Updated router DNS settings
* Verified DNS filtering functionality
* Monitored dashboard metrics
* Performed maintenance and updates

## Useful Commands

### Update Pi-hole

```bash
pihole -up
```

### Check Pi-hole Status

```bash
pihole status
```

### Restart DNS Service

```bash
pihole restartdns
```

### View Network Interfaces

```bash
ip a
```

## Outcome

Successfully created a working DNS sinkhole that blocks ads across multiple devices while strengthening Linux, networking, and troubleshooting skills.

## Future Improvements

* Add Unbound recursive DNS
* VLAN network segmentation
* VPN remote management
* Docker deployment
* Additional security hardening
