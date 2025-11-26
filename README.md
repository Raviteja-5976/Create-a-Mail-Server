# Self-Hosted Mail Server Using Mailcow (Dockerized)

This repository documents how I built a complete, secure, production-ready email server using **Mailcow (dockerized)** on a VPS.
It includes deployment steps, DNS configuration, screenshots placeholders, UI walkthrough, backup automation, and troubleshooting notes.

---

## 📌 Features of this Mail Server

* Full email server (SMTP, IMAP, POP3)
* Webmail (SOGo)
* Anti-spam (Rspamd)
* Antivirus (ClamAV)
* DKIM, SPF, DMARC support
* Auto SSL with Let’s Encrypt
* Admin control panel for managing mailboxes
* Docker-based easy management

---

## 🛠️ Prerequisites

| Requirement | Detail                                     |
| ----------- | ------------------------------------------ |
| Domain name | `example.com`                              |
| VPS         | **4GB RAM, 2vCPU, 80GB SSD**               |
| OS          | Ubuntu 22.04 LTS or similar                |
| Static IPv4 | Required for PTR record                    |
| Ports open  | 25, 80, 443, 587, 110, 995, 143, 993, 4190 |

---

## 📍 Server Hostname Setup

```bash
sudo hostnamectl set-hostname mail.example.com
echo "YOUR_SERVER_IP mail.example.com mail" | sudo tee -a /etc/hosts
```

Make sure your VPS provider PTR record points to:

```
mail.example.com
```

---

# 1️⃣ DNS Configuration

Create these DNS records at your DNS provider.

---

## A Record

```
Host: mail
Type: A
Value: YOUR_SERVER_IP
TTL: 3600
```

## MX Record

```
Host: @
Type: MX
Priority: 10
Value: mail.example.com.
```

## SPF Record

```
Host: @
Type: TXT
Value: "v=spf1 mx ~all"
```

---

## DKIM Record

Mailcow will generate this. (See walkthrough below.)

Example:

```
Host: dkim._domainkey
Type: TXT
Value: "v=DKIM1; k=rsa; p=MIIBIjANBgkqhkiG9…"
```

---

## DMARC Record

```
Host: _dmarc
Type: TXT
Value: "v=DMARC1; p=quarantine; rua=mailto:admin@example.com"
```

---

## PTR (Reverse DNS)

Set via your VPS provider:

```
YOUR_SERVER_IP → mail.example.com
```

---

# 2️⃣ Install Docker & Docker Compose

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y apt-transport-https ca-certificates curl gnupg lsb-release
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmour -o /usr/share/keyrings/docker.gpg

echo \
"deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker.gpg] \
https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" \
| sudo tee /etc/apt/sources.list.d/docker.list

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

---

# 3️⃣ Install Mailcow

```bash
cd /opt
sudo git clone https://github.com/mailcow/mailcow-dockerized.git
cd mailcow-dockerized

sudo ./generate_config.sh
```

Set:

```
MAILCOW_HOSTNAME=mail.example.com
```

Start Mailcow:

```bash
sudo docker compose pull
sudo docker compose up -d
```

---

# 4️⃣ Mailcow Admin UI Walkthrough

Upload these images later in your repo:

* `images/dashboard.png`
* `images/add-domain.png`
* `images/add-user.png`
* `images/dkim.png`
* `images/mailbox-list.png`

Use the placeholders below.

---

## 4.1 Login to Admin Panel

Open:

👉 `https://mail.example.com`
Use admin credentials created during setup.

![Dashboard](images/dashboard.png)

---

## 4.2 Add Domain

Navigation:

**Mailcow UI → Configuration → Mail Setup → Domains → Add Domain**

![Add Domain](images/add-domain.png)

Fill:

* Domain: `example.com`
* Max mailbox count: set as needed
* Max quota: e.g., `5000 MB`

---

## 4.3 Generate DKIM Keys

Navigate:

**Configuration → Mail Setup → Domains → DKIM**

![DKIM](images/dkim.png)

Click:

* **Generate new DKIM key**
* Paste the provided TXT into your DNS

---

## 4.4 Create Mailboxes (Users)

Path:

**Mailcow UI → Configuration → Mail Setup → Mailboxes → Add Mailbox**

![Add Mailbox](images/add-user.png)

Fill:

* Username: `yourname@example.com`
* Password
* Quota
* ACL & permissions as needed

---

## 4.5 Verify Mailboxes

![Mailbox List](images/mailbox-list.png)

You should see all created accounts here.

---

# 5️⃣ Firewall Setup

```bash
sudo apt install ufw -y
sudo ufw allow OpenSSH
sudo ufw allow 25/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 587/tcp
sudo ufw allow 993/tcp
sudo ufw enable
```

---

# 6️⃣ Sample docker-compose.yml Excerpt

Mailcow already provides a complete file, but here’s an example excerpt:

```yaml
services:
  postfix-mailcow:
    image: mailcow/postfix:latest
    ports:
      - "25:25"
      - "587:587"
    environment:
      - HOSTNAME=mail.example.com
    volumes:
      - postfix-vol:/var/spool/postfix
```

---

# 7️⃣ Backup Automation (Cron Script)

Create a local backup script:

`/opt/mailcow-backup.sh`

```bash
#!/bin/bash
BACKUP_DIR="/opt/mailcow-backups/$(date +%F)"
mkdir -p "$BACKUP_DIR"

cd /opt/mailcow-dockerized

# Backup mailcow data
docker compose exec -T mysql-mailcow mysqldump -u root --password=YOUR_DB_PASSWORD mailcow > "$BACKUP_DIR/mailcow.sql"

# Backup volumes
docker compose down
docker run --rm -v mailcow-dockerized_vmail-vol:/data -v $BACKUP_DIR:/backup alpine tar -czf /backup/vmail.tar.gz /data
docker compose up -d
```

Make executable:

```bash
sudo chmod +x /opt/mailcow-backup.sh
```

Add cron job:

```bash
sudo crontab -e
```

Cron entry (daily at 3 AM):

```
0 3 * * * /opt/mailcow-backup.sh
```

---

# 8️⃣ Testing Mail Flow

### Send test email

* Use Gmail/Outlook to send email to your new mailbox.
* Reply from your server to Gmail and check headers.

Headers should show:

✔ SPF = pass
✔ DKIM = pass
✔ DMARC = pass

---

# 9️⃣ Troubleshooting

### Login failed in admin panel?

* Reset container:

```bash
sudo docker compose down
sudo docker compose up -d
```

### DKIM not working?

* Your DNS provider may require `" "` around the value.
* Propagation may take 5–20 mins.

### Emails going to spam?

* Verify PTR record
* Avoid IPs on blacklists
* Confirm HELO = mail.example.com

---

# 🔐 Security Checklist

| Status | Item                          |
| ------ | ----------------------------- |
| ⬜      | PTR set correctly             |
| ⬜      | SPF configured                |
| ⬜      | DKIM TXT added                |
| ⬜      | DMARC monitoring mode enabled |
| ⬜      | Fail2ban installed            |
| ⬜      | UFW firewall active           |
| ⬜      | Regular backups scheduled     |
| ⬜      | System updated                |

---

# 📦 Useful Commands

```bash
docker compose ps
docker compose logs -f
docker compose up -d
docker compose down
```
---
