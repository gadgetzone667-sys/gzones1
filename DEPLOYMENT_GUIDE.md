# 🚀 Live Production Deployment Guide: GadgetZone

This document provides a step-by-step walkthrough to deploy the **GadgetZone** fullstack platform from your local Windows machine (using **Command Prompt / CMD**) to a **live Linux server** (Ubuntu / AlmaLinux / Debian / RHEL / AWS / DigitalOcean / Hetzner) using **GitHub** and **Docker Compose**.

---

## 📋 Table of Contents
1. [Prerequisites](#1-prerequisites)
2. [Step 1: Push Local Project to GitHub (from Windows CMD)](#step-1-push-local-project-to-github-from-windows-cmd)
3. [Step 2: Connect to Your Live Server (from Windows CMD via SSH)](#step-2-connect-to-your-live-server-from-windows-cmd-via-ssh)
4. [Step 3: Clone Project on the Server](#step-3-clone-project-on-the-server)
5. [Step 4: Configure Production Environment Variables (.env)](#step-4-configure-production-environment-variables-env)
6. [Step 5: Run Automated Deployment (Docker Compose)](#step-5-run-automated-deployment-docker-compose)
7. [Step 6: Create the Master Admin Account](#step-6-create-the-master-admin-account)
8. [Step 7: Domain Name & Free SSL Setup (HTTPS)](#step-7-domain-name--free-ssl-setup-https)
9. [Step 8: How to Deploy Future Code Updates](#step-8-how-to-deploy-future-code-updates)
10. [Useful Server Management Commands](#useful-server-management-commands)

---

## 1. Prerequisites

Before starting, make sure you have:
- **Local Machine**: Windows with [Git installed](https://git-scm.com/download/win).
- **GitHub Account**: A GitHub account with a new, empty repository created (e.g., `gadgetzone`).
- **Live Server (VPS)**:
  - Any cloud provider (AWS EC2, DigitalOcean, Hetzner, Linode, Hostinger, Contabo).
  - Operating System: **Ubuntu 22.04 / 24.04 LTS** or **AlmaLinux 9 / Rocky Linux 9**.
  - Minimum hardware: 2 vCPU, 2 GB RAM (4 GB recommended).
  - Public IP Address (e.g., `203.0.113.50`) and root / sudo SSH access.
- **Domain Name** (Optional, for HTTPS): e.g., `gzones.in`.

---

## Step 1: Push Local Project to GitHub (from Windows CMD)

1. Open **Command Prompt (CMD)** on your Windows machine:
   - Press `Win + R`, type `cmd`, and press `Enter`.

2. Navigate to your project folder:
   ```cmd
   cd /d G:\project\gzones1-main
   ```

3. Verify Git is installed:
   ```cmd
   git --version
   ```

4. Initialize a new local Git repository:
   ```cmd
   git init
   ```

5. Set your Git user details (if not done previously):
   ```cmd
   git config --global user.name "Your Name"
   git config --global user.email "your-email@example.com"
   ```

6. Add all project files to Git:
   ```cmd
   git add .
   ```

7. Create your initial commit:
   ```cmd
   git commit -m "feat: initial production-ready codebase"
   ```

8. Set the primary branch to `main`:
   ```cmd
   git branch -M main
   ```

9. Link your local project to your GitHub repository:
   *(Replace `<YOUR-USERNAME>` and `<YOUR-REPO>` with your actual GitHub details)*
   ```cmd
   git remote add origin https://github.com/<YOUR-USERNAME>/<YOUR-REPO>.git
   ```

10. Push the code to GitHub:
    ```cmd
    git push -u origin main
    ```
    *(When prompted, sign in via browser or use a GitHub Personal Access Token as password).*

---

## Step 2: Connect to Your Live Server (from Windows CMD via SSH)

1. In the same or a new **Command Prompt (CMD)** window, connect to your VPS via SSH:
   ```cmd
   ssh root@YOUR_SERVER_IP
   ```
   *Example: `ssh root@203.0.113.50`*

   *(If using an SSH private key file like AWS `.pem`):*
   ```cmd
   ssh -i "C:\path\to\your-key.pem" ubuntu@YOUR_SERVER_IP
   ```

2. When asked `Are you sure you want to continue connecting (yes/no/[fingerprint])?`, type:
   ```text
   yes
   ```
   Then enter your server root password. You are now inside the live server terminal.

---

## Step 3: Clone Project on the Server

1. Update package lists and install Git (if missing):
   - **For Ubuntu / Debian:**
     ```bash
     sudo apt update && sudo apt upgrade -y
     sudo apt install -y git curl
     ```
   - **For AlmaLinux / Rocky / CentOS:**
     ```bash
     sudo dnf update -y
     sudo dnf install -y git curl
     ```

2. Clone your GitHub repository:
   ```bash
   git clone https://github.com/<YOUR-USERNAME>/<YOUR-REPO>.git gadgetzone
   ```

3. Navigate into the cloned project directory:
   ```bash
   cd gadgetzone
   ```

---

## Step 4: Configure Production Environment Variables (.env)

1. Create your production `.env` configuration file from the template:
   ```bash
   cp .env.example .env
   ```

2. Open the file in the nano editor:
   ```bash
   nano .env
   ```

3. Review and adjust the settings:
   ```ini
   PORT=5000
   
   # Set a strong secret key for JWT session tokens (or let deploy.sh auto-generate one)
   JWT_SECRET=replace_with_a_super_secure_random_string_here
   
   # Database:
   # Option A: Local MongoDB container (Default - no cloud setup needed)
   MONGODB_URI=mongodb://mongodb:27017/GadgetZone
   
   # Option B: MongoDB Atlas (Uncomment if using Atlas Cloud DB)
   # MONGODB_URI=mongodb+srv://<username>:<password>@cluster0.mongodb.net/GadgetZone?retryWrites=true&w=majority
   
   # Optional: Google OAuth (for Google Login)
   # GOOGLE_CLIENT_ID=your_google_client_id.apps.googleusercontent.com
   # GOOGLE_CLIENT_SECRET=your_google_client_secret
   
   # Optional: Email SMTP (for password reset emails)
   # SMTP_HOST=smtp.gmail.com
   # SMTP_PORT=587
   # SMTP_USER=your-email@gmail.com
   # SMTP_PASS=your-gmail-app-password
   # SMTP_FROM="GadgetZone Support <your-email@gmail.com>"
   ```

4. Save and exit nano:
   - Press `Ctrl + O`, then `Enter` to save.
   - Press `Ctrl + X` to exit.

---

## Step 5: Run Automated Deployment (Docker Compose)

The project includes an enterprise-ready automated deployment script [`deploy.sh`](file:///g:/project/gzones1-main/deploy.sh) that:
- Automatically installs Docker and Docker Compose (if not already installed).
- Configures firewall ports (`80`, `443`, `8080`).
- Generates secure cryptographic JWT secrets.
- Compiles the React + Vite frontend inside high-performance Nginx.
- Builds and starts Express Backend and MongoDB 7.0 containers.
- Verifies system health.

1. Make the deployment scripts executable:
   ```bash
   chmod +x deploy.sh update.sh
   ```

2. Run the deployment script:
   ```bash
   ./deploy.sh
   ```

3. Once completed, your services will be running:
   - 🌐 **Storefront**: `http://YOUR_SERVER_IP/`
   - 🛡️ **Admin Portal**: `http://YOUR_SERVER_IP:8080/`
   - 🔌 **Backend Health API**: `http://YOUR_SERVER_IP/api/health`

---

## Step 6: Create the Master Admin Account

To ensure absolute security, no administrator password is stored in plaintext in `.env`. Instead, create your initial admin account securely via the CLI:

1. Run this command inside the project directory:
   ```bash
   docker compose exec -it backend node src/utils/createAdmin.js
   ```

2. The interactive prompt will ask:
   - **Admin Name**: `Admin`
   - **Admin Email**: `admin@gzones.in`
   - **Admin Password**: *(Type your secure password)*

3. Once created, open `http://YOUR_SERVER_IP:8080/` (or `http://YOUR_SERVER_IP/admin`) in your web browser and log in with your credentials.

---

## Step 7: Domain Name & Free SSL Setup (HTTPS)

### 1. Point DNS Records
Log in to your domain registrar (GoDaddy, Namecheap, Cloudflare, Hostinger) and create `A Records`:
| Type | Host | Points To | TTL |
| :--- | :--- | :--- | :--- |
| **A** | `@` | `YOUR_SERVER_IP` | Automatic / 300 |
| **A** | `www` | `YOUR_SERVER_IP` | Automatic / 300 |
| **A** | `admin` | `YOUR_SERVER_IP` | Automatic / 300 |

### 2. Obtain Free SSL Certificates (Certbot)
1. Install Certbot on the server:
   - **Ubuntu/Debian**:
     ```bash
     sudo apt install -y certbot
     ```
   - **AlmaLinux/RHEL**:
     ```bash
     sudo dnf install -y epel-release
     sudo dnf install -y certbot
     ```

2. Stop the frontend container temporarily so port 80 is free for verification:
   ```bash
   docker compose stop frontend
   ```

3. Request certificates:
   *(Replace `gzones.in` with your actual domain name)*
   ```bash
   sudo certbot certonly --standalone \
     -d gzones.in \
     -d www.gzones.in \
     -d admin.gzones.in \
     --agree-tos --register-unsafely-without-email
   ```

4. Give read permissions so Nginx inside Docker can read the certificates:
   ```bash
   sudo chmod -R 755 /etc/letsencrypt/live /etc/letsencrypt/archive
   ```

5. Restart the containers:
   ```bash
   docker compose up -d
   ```

Your site is now fully secured with **HTTPS**:
- Storefront: `https://yourdomain.com/`
- Admin Portal: `https://admin.yourdomain.com/`

---

## Step 8: How to Deploy Future Code Updates

When you make changes to your code locally in Windows:

### 1. Push changes from Windows CMD:
```cmd
cd /d G:\project\gzones1-main
git add .
git commit -m "Update product page and checkout flow"
git push origin main
```

### 2. Pull & rebuild on the live server (via SSH in CMD):
```bash
ssh root@YOUR_SERVER_IP
cd gadgetzone
./update.sh
```

The [`update.sh`](file:///g:/project/gzones1-main/update.sh) script will:
1. Pull the latest code from GitHub (`git pull`).
2. Recompile only updated containers (zero downtime).
3. Verify that the API and frontend remain healthy.

---

## 🛠️ Useful Server Management Commands

Run these inside `/root/gadgetzone` on the server:

| Task | Command |
| :--- | :--- |
| **View status of all containers** | `docker compose ps` |
| **View real-time logs** | `docker compose logs -f` |
| **View backend API logs only** | `docker compose logs -f backend` |
| **View frontend / Nginx logs** | `docker compose logs -f frontend` |
| **Restart all services** | `docker compose restart` |
| **Stop all services** | `docker compose down` |
| **Check server memory & CPU** | `docker stats` |
| **Run database seed script** | `docker compose exec -it backend node src/seed.js` |
| **Re-create / Reset Admin user** | `docker compose exec -it backend node src/utils/createAdmin.js` |

