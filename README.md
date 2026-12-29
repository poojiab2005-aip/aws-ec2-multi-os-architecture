# AWS EC2 Multi-OS Architecture

Comprehensive documentation and architecture for deploying and securely connecting to three AWS EC2 (`t3.micro`) instances running different Linux distributions in the **ap-south-1b (Mumbai)** Availability Zone.

## Architecture Diagram

![AWS EC2 Multi-OS Architecture](AWS%20EC2%20Multi-OS%20Architecture.png)

## EC2 Instance Inventory

| Instance Name | Operating System | Instance Type | Region / AZ | SSH User |
| :--- | :--- | :--- | :--- | :--- |
| **SBI_SERVER_1** | Red Hat Enterprise Linux | `t3.micro` | `ap-south-1b` | `ec2-user` → `root` |
| **ICICI_SERVER_1** | Ubuntu 26.04.1 LTS | `t3.micro` | `ap-south-1b` | `ubuntu` → `root` |
| **HDFC_SERVER_1** | Amazon Linux 2023 | `t3.micro` | `ap-south-1b` | `ec2-user` → `root` |

## Step-by-Step Connection Workflows

### 1. SBI_SERVER_1 (Red Hat Enterprise Linux)
![SBI Server EC2 Flow](SBI_SERVER(EC2).png)

### 2. ICICI_SERVER_1 (Ubuntu 26.04.1 LTS)
![ICICI Server EC2 Flow](ICICI_SERVER(EC2).png)

### 3. HDFC_SERVER_1 (Amazon Linux 2023)
![HDFC Server EC2 Flow](HDFC_SERVER(EC2).png)

## Standard SSH Connection Commands

```bash
# 1. Set proper permissions on your private key
chmod 400 "your-key.pem"

# 2. Connect to the EC2 instance (use 'ec2-user' for RHEL/Amazon Linux or 'ubuntu' for Ubuntu)
ssh -i "your-key.pem" <username>@<public-dns-or-ip>

# 3. Verify logged-in user and elevate to root
whoami
sudo -i

You are already in the exact right place! Follow these 3 quick steps right on the screen you have open:

1. **Select all & delete** the 2 lines currently inside the big white editor box (lines 1 and 2).
2. **Copy and paste** the Markdown block below directly into the editor box (notice how the image filenames match your exact uploaded files in the left sidebar—including `%20` for spaces in `AWS EC2 Multi-OS Architecture.png`):

```markdown
# AWS EC2 Multi-OS Architecture

Comprehensive documentation and architecture for deploying and securely connecting to three AWS EC2 (`t3.micro`) instances running different Linux distributions in the **ap-south-1b (Mumbai)** Availability Zone.

## Architecture Diagram

![AWS EC2 Multi-OS Architecture](AWS%20EC2%20Multi-OS%20Architecture.png)

## EC2 Instance Inventory

| Instance Name | Operating System | Instance Type | Region / AZ | SSH User |
| :--- | :--- | :--- | :--- | :--- |
| **SBI_SERVER_1** | Red Hat Enterprise Linux | `t3.micro` | `ap-south-1b` | `ec2-user` → `root` |
| **ICICI_SERVER_1** | Ubuntu 26.04.1 LTS | `t3.micro` | `ap-south-1b` | `ubuntu` → `root` |
| **HDFC_SERVER_1** | Amazon Linux 2023 | `t3.micro` | `ap-south-1b` | `ec2-user` → `root` |

## Step-by-Step Connection Workflows

### 1. SBI_SERVER_1 (Red Hat Enterprise Linux)
![SBI Server EC2 Flow](SBI_SERVER(EC2).png)

### 2. ICICI_SERVER_1 (Ubuntu 26.04.1 LTS)
![ICICI Server EC2 Flow](ICICI_SERVER(EC2).png)

### 3. HDFC_SERVER_1 (Amazon Linux 2023)
![HDFC Server EC2 Flow](HDFC_SERVER(EC2).png)

## Standard SSH Connection Commands

```bash
# 1. Set proper permissions on your private key
chmod 400 "your-key.pem"

# 2. Connect to the EC2 instance (use 'ec2-user' for RHEL/Amazon Linux or 'ubuntu' for Ubuntu)
ssh -i "your-key.pem" <username>@<public-dns-or-ip>

# 3. Verify logged-in user and elevate to root
whoami
sudo -i

```

```

