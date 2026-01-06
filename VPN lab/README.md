## pfSense VPN Lab

This lab demonstrates how to configure and use a VPN service on pfSense by creating a Certificate Authority (CA), server certificate, and client certificate, and then connecting a Windows VM to the VPN using OpenVPN.

## Overview
- Created a Certificate Authority (CA) in pfSense
- Generated server and client certificates for authentication
- Exported a Windows-compatible OpenVPN client configuration
- Connected a Windows VM to pfSense through a secure VPN tunnel
- Verified that the Windows VM received a VPN-assigned IPv4 address
- Tested connectivity and reviewed firewall logs to confirm VPN routing

## Tools Used
- pfSense Firewall
- OpenVPN
- Windows 10 VM
- VirtualBox Networking (NAT + Internal Network)

## What This Lab Shows
- How certificate-based VPN authentication works
- How pfSense assigns virtual tunnel IPs to VPN clients
- How outbound traffic is routed through a secure tunnel
- How to validate VPN behavior using firewall logs
- Practical exposure to secure remote-access VPN concepts

## Report
See **VPN lab.pdf** for the full lab report, screenshots, and findings.
>>>>>>> cbe85fbf47ce9dd06e1c20f9abbe94947a0d5bba
