# 🛠️ AWS CLI Setup Guide

## 📝 Overview
The AWS Command Line Interface (CLI) is a unified tool to manage your AWS services. For HTB labs like **Three**, we use it to interact with S3 buckets.

---

## ⚙️ Installation Steps (Linux)

### 1. Download the Installer
Use `curl` to download the AWS CLI zipped package.
```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
```

![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 1 - Fundamental Exploitation/04 Three/evidence/screenshots/AMS CLI/aws_download.png]]

### 2. Unzip the Package
Extract the contents of the downloaded zip file.
```bash
unzip awscliv2.zip
```

![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 1 - Fundamental Exploitation/04 Three/evidence/screenshots/AMS CLI/aws_unzip.png]]

### 3. Run the Install Script
Navigate to the extracted folder and run the install script with `sudo`.
```bash
cd aws
sudo ./install
```

![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 1 - Fundamental Exploitation/04 Three/evidence/screenshots/AMS CLI/aws_install_command.png]]

---

## ✅ Verification
Check the version to ensure the installation was successful.
```bash
aws --version
```

![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 1 - Fundamental Exploitation/04 Three/evidence/screenshots/AMS CLI/aws_version_check.png]]

---

## 🛠️ Configuration
For HTB labs, you often need to configure a temporary profile. You can use dummy data if an endpoint is provided.
```bash
aws configure
```

- **Access Key:** `tmp`
- **Secret Key:** `tmp`
- **Region:** `tmp`
- **Format:** `tmp`

![[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 1 - Fundamental Exploitation/04 Three/evidence/screenshots/AMS CLI/aws_configure.png]]

---
> [!TIP]
> Use the `--endpoint` flag when interacting with local S3 services (e.g., `--endpoint=http://s3.thetoppers.htb/`).

---

## 🔙 Navigation
> [!ABSTRACT] **Return to Walkthrough**
> [[Pentest-Labs-Vault/Solved_Machines/HackTheBox/Tier 1 - Fundamental Exploitation/04 Three/02_Enumeration|📂 Back to Enumeration: Three →]]
