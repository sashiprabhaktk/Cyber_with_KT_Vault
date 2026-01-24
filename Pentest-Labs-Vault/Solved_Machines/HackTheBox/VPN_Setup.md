# 🌐 HTB VPN Setup Guide

Establishing a secure connection to the Hack The Box network is the first step for any machine. This guide covers the standard OpenVPN setup.

## 1. Download Configuration
- **Step 1:** Go to the HTB "Access" page or Starting Point and download your `.ovpn` configuration file.
![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/resources/screenshots/vpn_download.png]]

- **Step 2:** Verify the file in your terminal.
![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/resources/screenshots/ovpn_file.png|500]]

## 2. Establishing Connection
- **Step 3:** Use `openvpn` to start the connection.
```bash
sudo openvpn your_file.ovpn
```
![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/resources/screenshots/openvpn_start.png]]

## 3. Verification
- **Step 4:** Check the HTB Dashboard to confirm the "Connected" status.
![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/resources/screenshots/htb_connected.png|500]]

- **Step 5:** Confirm VPN status in the HTB UI.
![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/resources/screenshots/vpn_status.png|500]]

- **Step 6:** Verify the `tun0` interface on your local machine.
```bash
ip a show tun0
```

![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/resources/screenshots/tun0_interface.png]]

---
> [!TIP]
> Always ensure your VPN is active before starting any reconnaissance.

