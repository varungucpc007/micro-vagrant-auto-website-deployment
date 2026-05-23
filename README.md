# micro-vagrant-auto-website-deployment

This project explains how to automatically deploy a static website on a Vagrant Ubuntu Virtual Machine using a Shell Script, Nginx, and Git.

---

# Requirements

Install the following software before starting:

- Vagrant
- VirtualBox
- Git Bash

---

# Step 1: Create and Start Vagrant VM

Open Git Bash inside your Vagrant project folder and run:

```bash
vagrant up
```

---

# Step 2: Connect to Vagrant VM

```bash
vagrant ssh
```

---

# Step 3: Create Shell Script

Create a new script file:

```bash
nano script.sh
```

Paste the following script inside the file:

```bash
#!/bin/bash

set -e  # Exit on any error

# Update package list and install required packages
apt update -y
apt install -y nginx git

# Clean default web directory safely
rm -rf /var/www/html/*

# Prepare working directory
rm -rf h1
mkdir -p h1
cd h1

# Clone repository
git clone https://github.com/<YOUR REPO NAME> .

# Move files to nginx directory
mv * /var/www/html/

# Set proper permissions
chown -R www-data:www-data /var/www/html
chmod -R 755 /var/www/html

# Enable and start nginx
systemctl enable nginx
systemctl start nginx
systemctl restart nginx
```

---

# Step 4: Save and Exit Nano

Press:

```bash
CTRL + X
```

Then press:

```bash
Y
```

Then press:

```bash
ENTER
```

---

# Step 5: Give Execute Permission

```bash
chmod +x script.sh
```

---

# Step 6: Run Script

Execute the script using sudo:

```bash
sudo bash script.sh
```

---

# Step 7: Get VM IP Address

```bash
ip a
```

Copy the IP address of:

```bash
enp0s8
```

Example:

```bash
192.168.56.10
```

Paste the IP address into Chrome browser.

---

# Step 8: Website Live

Your static website is now successfully deployed on the Vagrant Ubuntu VM using automation script.

---

# Project Workflow

1. Start Vagrant VM
2. Connect via SSH
3. Create deployment script
4. Install Nginx & Git
5. Clone GitHub repository
6. Move files to Nginx directory
7. Start Nginx server
8. Access website in browser

---

# Commands Summary

| Command | Description |
|---------|-------------|
| `vagrant up` | Start Vagrant VM |
| `vagrant ssh` | Connect to VM |
| `nano script.sh` | Create shell script |
| `chmod +x script.sh` | Give execute permission |
| `sudo bash script.sh` | Run deployment script |
| `ip a` | Show VM IP address |

---

# Technologies Used

- Ubuntu
- Vagrant
- VirtualBox
- Nginx
- Git
- Shell Scripting

---

# GitHub Repository Used

```bash
https://github.com/<YOUR REPO NAME>
```

---