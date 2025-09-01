# SSL-Certificate-Creation

# SSL Certificate Project Manual  
**Domain:** `hunterdoesit.ddns.net`  
**Platform:** DigitalOcean (Ubuntu Droplet) + No-IP Dynamic DNS  
**Completed:** Sep 1, 2025  

---

## 📝 Narrative Introduction
This project was my first complete end-to-end experience building and securing a server. I started with a fresh DigitalOcean Ubuntu droplet and a dynamic DNS hostname from No-IP. My goal was to serve a custom web page over HTTPS using a real, trusted SSL certificate.  

At first, I had to navigate the basics: logging into the droplet with SSH password authentication, resetting the root password through the DigitalOcean dashboard, and learning how to confirm the trust prompt with `yes`. I also created a dynamic DNS A record for my hostname (`hunterdoesit.ddns.net`), initially pointed it at the wrong IP, then fixed it to the droplet’s public IP and verified it with `ping` and `dig`.  

Once inside the server, I hardened it with UFW firewall rules, installed Nginx, and confirmed it was active. I built a custom web root at `/var/www/hunterdoesit/html`, created a test HTML page, and configured a dedicated Nginx server block for my hostname. Along the way, I discovered that Linux commands often succeed silently (`mkdir` prints nothing), got stuck inside `nano` and learned how to escape it, and eventually adopted heredocs (`cat <<'EOF'`) to reliably create config files.  

When HTTP was working, I moved on to SSL. I installed Certbot, used its Nginx plugin to request a Let’s Encrypt certificate, and successfully deployed HTTPS with automatic HTTP→HTTPS redirection. Seeing the message  
Congratulations! You have successfully enabled HTTPS on https://hunterdoesit.ddns.net

I verified the result with both curl and my browser (padlock icon confirmed it), inspected the certificate details with `openssl`, and tested auto-renewal with `systemctl` and a `certbot renew --dry-run`. I also kept track of my troubleshooting moments: when to run commands on VM vs droplet, how to answer SSH prompts, what to do when `curl` wasn’t installed on my laptop, and how to confirm success at each step.  

By the end of this project, I had taken a raw droplet and turned it into a public-facing, HTTPS-secured server — gaining practical experience in Linux administration, DNS, SSH, firewall management, Nginx configuration, TLS/SSL, and troubleshooting workflows.  

---

## 🔑 Summary of IT Skills I Practiced
- **Linux System Administration**
  - Package management with `apt`, service control with `systemctl`
  - Filesystem & permissions: `mkdir`, `ls`, `cat`, `echo`, `chmod`, `chown`
  - Editing & alternatives: `nano` and heredocs (`cat <<'EOF'`)
- **Networking & DNS**
  - Creating an **A record** in No-IP
  - Distinguishing **home IP vs. droplet public IP**
  - Verifying DNS with `ping` and `dig`
- **SSH & Remote Access**
  - First-time SSH trust prompt (host key fingerprint) → typing `yes`
  - Password login flows & **resetting DigitalOcean root password**
- **Firewall & Security**
  - Configuring UFW: `OpenSSH` and `Nginx Full` (ports 22/80/443)
- **Web Server Administration (Nginx)**
  - Installing Nginx; enabling and verifying service
  - Creating a custom web root and Nginx **server block** (virtual host)
- **TLS/SSL Certificates**
  - Installing **Certbot**, obtaining a Let’s Encrypt cert
  - Enforcing HTTP→HTTPS redirects via Certbot’s Nginx plugin
  - Inspecting cert issuer/dates with `openssl`
  - Verifying **auto-renew** with `systemd` timer + `certbot renew --dry-run`
- **Troubleshooting & Workflow**
  - Deciding where to run commands (**laptop vs. droplet vs. VM**)
  - Handling “command not found” locally; testing on the server instead
  - Escaping `nano` and avoiding editor issues by generating files from the shell  

---## 📚 Table of Contents
- [Section 0 — Environment & Prereqs](#section-0--environment--prereqs)
- [Section 1 — Installing Ubuntu / Creating Droplet](#section-1--installing-ubuntu--creating-droplet)
- [Section 2 — First SSH Login (Password Flow)](#section-2--first-ssh-login-password-flow)
- [Section 3 — DNS with No-IP (hunterdoesitddnsnet)](#section-3--dns-with-no-ip-hunterdoesitddnsnet)
- [Section 4 — Firewall (UFW) & Nginx Install](#section-4--firewall-ufw--nginx-install)
- [Section 5 — Web Root & Test Page](#section-5--web-root--test-page)
- [Section 6 — Nginx Server Block (Virtual Host)](#section-6--nginx-server-block-virtual-host)
- [Section 7 — Test Over HTTP](#section-7--test-over-http)
- [Section 8 — SSL with Certbot (Let’s Encrypt)](#section-8--ssl-with-certbot-lets-encrypt)
- [Section 9 — Verify HTTPS & Certificate](#section-9--verify-https--certificate)
- [Section 10 — Auto-Renew Verification](#section-10--auto-renew-verification)
- [Section 11 — Troubleshooting Log (My Real Questions & Fixes)](#section-11--troubleshooting-log-my-real-questions--fixes)
- [Section 12 — Next Steps & Hardening](#section-12--next-steps--hardening)
- [Appendix A — Command Index (Copy/Paste)](#appendix-a--command-index-copypaste)
- [Appendix B — Files & Paths Created](#appendix-b--files--paths-created)
- [Appendix C — Final State Checklist](#appendix-c--final-state-checklist)
- [Changelog](#changelog)

## Section 0 — Environment & Prereqs
- Local machine with terminal/SSH client.
- **VirtualBox Ubuntu VM** (for practice) — not used for public-facing HTTPS in this project.
- **DigitalOcean Ubuntu droplet** (public-facing server).
- **No-IP account** for dynamic DNS hostname.

> **Important mental model I learned:**  
> - *Where do I run commands?*  
>   - DNS + browser tests → **my laptop**  
>   - Nginx/Certbot/firewall config → **the droplet**  
>   - The VirtualBox VM was separate (used only for self-signed tests if needed).

---

## Section 1 — Installing Ubuntu / Creating Droplet
- Installed **Ubuntu** in VirtualBox (for local learning/tests).  
- Created a **DigitalOcean Ubuntu droplet** and chose **Password login** (not SSH key).  
- Noted the droplet public IPv4 (used later in DNS and SSH).

---

## Section 2 — First SSH Login (Password Flow)
From my laptop:
```bash
ssh root@<droplet-ip>
First-time prompt appeared:

vbnet
Copy code
The authenticity of host '<ip>' can't be established...
Are you sure you want to continue connecting (yes/no/[fingerprint])?
I typed: yes

I had password issues (I believed it was right).
Fix: In DigitalOcean → Access → Reset Root Password → got temp password by email → logged in → forced to set a new root password.

Successful login prompt:

ruby
Copy code
root@Anjali-Network:~#
Section 3 — DNS with No-IP (hunterdoesit.ddns.net)
In No-IP dashboard, I created/edited:

Hostname: hunterdoesit.ddns.net

Type: A

Content: (should be) droplet public IP

Initially it pointed to my home IP by mistake.

I updated the A record to the droplet’s IP and waited a few minutes.

Verification (from laptop):

bash
Copy code
ping -c 2 hunterdoesit.ddns.net
dig hunterdoesit.ddns.net +short
While waiting on DNS, I SSH’d directly by IP:

bash
Copy code
ssh root@<droplet-ip>


####Section 4 — Firewall (UFW) & Nginx Install
On the droplet:

bash
Copy code
apt update && apt upgrade -y
apt install -y nginx
ufw allow OpenSSH
ufw allow "Nginx Full"
ufw enable
systemctl enable --now nginx
systemctl status nginx   # saw: Active: active (running)
Question I asked: “Update the server & install Nginx — on VM or droplet?”
Answer: Droplet (public server that the hostname points to).




######Section 5 — Web Root & Test Page
On the droplet:

bash
Copy code
mkdir -p /var/www/hunterdoesit/html
ls -ld /var/www/hunterdoesit/html
echo "Hello from hunterdoesit.ddns.net over HTTP!" > /var/www/hunterdoesit/html/index.html
cat /var/www/hunterdoesit/html/index.html
Learned that mkdir prints nothing when it succeeds (confirmed with ls).

#####Section 6 — Nginx Server Block (Virtual Host)
First I tried nano:

bash
Copy code
nano /etc/nginx/sites-available/hunterdoesit.ddns.net
I got stuck in nano and figured out how to exit (Ctrl+O, Enter to save; Ctrl+X to exit).

To avoid the editor, I used a heredoc instead:

bash
Copy code
cat >/etc/nginx/sites-available/hunterdoesit.ddns.net <<'EOF'
server {
    listen 80;
    listen [::]:80;
    server_name hunterdoesit.ddns.net;

    root /var/www/hunterdoesit/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
EOF
Enabled the site and reloaded Nginx:

bash
Copy code
ln -s /etc/nginx/sites-available/hunterdoesit.ddns.net /etc/nginx/sites-enabled/
[ -e /etc/nginx/sites-enabled/default ] && rm /etc/nginx/sites-enabled/default || true
nginx -t && systemctl reload nginx




#######Section 7 — Test Over HTTP
From droplet:

bash
Copy code
curl -I http://hunterdoesit.ddns.net
Got HTTP/1.1 200 OK.

From laptop:

I tried curl and saw command not found.

Solution: test in a browser, or run curl on the droplet (which I did).

#########Section 8 — SSL with Certbot (Let’s Encrypt)
On the droplet:

bash
Copy code
apt install -y certbot python3-certbot-nginx
certbot --nginx -d hunterdoesit.ddns.net --redirect
Entered email, agreed to ToS, selected redirect.

Saw:

nginx
Copy code
Successfully deployed certificate for hunterdoesit.ddns.net ...
Congratulations! You have successfully enabled HTTPS on https://hunterdoesit.ddns.net



#####Section 9 — Verify HTTPS & Certificate
From droplet:

bash
Copy code
curl -I https://hunterdoesit.ddns.net    # saw HTTP/2 200 (or 301 then 200)
In browser:

Navigated to https://hunterdoesit.ddns.net → padlock present.

Cert details (issuer/dates) from droplet:

bash
Copy code
openssl s_client -connect hunterdoesit.ddns.net:443 -servername hunterdoesit.ddns.net </dev/null 2>/dev/null \
| openssl x509 -noout -issuer -subject -dates



####Section 10 — Auto-Renew Verification
On the droplet:

bash
Copy code
systemctl status certbot.timer     # active (waiting)
certbot renew --dry-run           # renewal simulation complete




#####Section 11 — Troubleshooting Log (My Real Questions & Fixes)
Q: “Do I run ‘Update & install Nginx’ on the VM or droplet?”
A: On the droplet (the public server).

Q: “SSH shows an authenticity prompt — do I type yes?”
A: Yes, first time only, to trust and save host key.

Q: “Password didn’t work; what is it asking for?”
A: Since I chose password login, I reset root password in DO dashboard → logged in with temp → forced to set a new one.

Q: “Could not resolve hostname when trying to SSH with the No-IP name.”
A: DNS still pointed to home IP / not propagated. I fixed the A record to droplet IP, waited, and meanwhile SSH’d via raw IP.

Q: “mkdir did nothing — did it work?”
A: Yes, successful commands often print nothing. Verified with ls -ld.

Q: “Stuck in nano — how do I exit?”
A: Ctrl+O (save), Enter, Ctrl+X (exit). I later used a heredoc to avoid editor friction.

Q: “curl command not found on my laptop.”
A: Tested via browser, or used curl on the droplet, which has it.

Q: “When will I know I created the SSL certificate?”
A: Certbot prints a success message, Nginx gets updated, and the site loads with a padlock at https://....

######Section 12 — Next Steps & Hardening
On the droplet:

bash
Copy code
# Create a non-root sudo user
adduser anjali
usermod -aG sudo anjali

# (Optional) Lock down SSH once keys are set up:
# nano /etc/ssh/sshd_config
#   PermitRootLogin no
#   PasswordAuthentication no   # only after SSH keys are working
# systemctl reload ssh

# Keep system patched
apt update && apt upgrade -y

# Inspect certs later
certbot certificates



#####Appendix A — Command Index (Copy/Paste)

These are all the commands I used from Sections 1-12
bash
Copy code
# --- SSH (laptop) ---
ssh root@<droplet-ip>
# type 'yes' at first authenticity prompt

# --- DNS tests (laptop) ---
ping -c 2 hunterdoesit.ddns.net
dig hunterdoesit.ddns.net +short

# --- System update & firewall (droplet) ---
apt update && apt upgrade -y
apt install -y nginx
ufw allow OpenSSH
ufw allow "Nginx Full"
ufw enable
systemctl enable --now nginx
systemctl status nginx

# --- Web root (droplet) ---
mkdir -p /var/www/hunterdoesit/html
echo "Hello from hunterdoesit.ddns.net over HTTP!" > /var/www/hunterdoesit/html/index.html
cat /var/www/hunterdoesit/ddns.net/html/index.html  # (typo check: correct path is /var/www/hunterdoesit/html/index.html)

# --- Nginx server block (droplet) ---
cat >/etc/nginx/sites-available/hunterdoesit.ddns.net <<'EOF'
server {
    listen 80;
    listen [::]:80;
    server_name hunterdoesit.ddns.net;
    root /var/www/hunterdoesit/html;
    index index.html;
    location / {
        try_files $uri $uri/ =404;
    }
}
EOF
ln -s /etc/nginx/sites-available/hunterdoesit.ddns.net /etc/nginx/sites-enabled/ 2>/dev/null || true
[ -e /etc/nginx/sites-enabled/default ] && rm /etc/nginx/sites-enabled/default || true
nginx -t && systemctl reload nginx

# --- HTTP tests ---
curl -I http://hunterdoesit.ddns.net

# --- Certbot (droplet) ---
apt install -y certbot python3-certbot-nginx
certbot --nginx -d hunterdoesit.ddns.net --redirect

# --- HTTPS tests ---
curl -I https://hunterdoesit.ddns.net
openssl s_client -connect hunterdoesit.ddns.net:443 -servername hunterdoesit.ddns.net </dev/null 2>/dev/null \
| openssl x509 -noout -issuer -subject -dates

# --- Auto-renew ---
systemctl status certbot.timer
certbot renew --dry-run

# --- Hardening (optional) ---
adduser anjali
usermod -aG sudo anjali
# edit /etc/ssh/sshd_config (disable root/password once keys are set)
# systemctl reload ssh



###Appendix B — Files & Paths Created


Web root:

/var/www/hunterdoesit/html/index.html

Nginx site config:

/etc/nginx/sites-available/hunterdoesit.ddns.net

Symlink → /etc/nginx/sites-enabled/hunterdoesit.ddns.net

Let’s Encrypt certs/keys (managed by Certbot):

/etc/letsencrypt/live/hunterdoesit.ddns.net/fullchain.pem

/etc/letsencrypt/live/hunterdoesit.ddns.net/privkey.pem

Logs / status:

journalctl -u nginx

/var/log/letsencrypt/ (Certbot)

Appendix C — Final State Checklist
 hunterdoesit.ddns.net A record → droplet public IP

 UFW enabled; OpenSSH and Nginx Full allowed

 Nginx active (running); custom server block enabled

 Test page served over HTTP (200 OK)

 Certbot obtained Let’s Encrypt cert and configured Nginx

 HTTPS works; browser shows padlock

 Auto-renew timer active; dry-run renewal successful

 Troubleshooting steps documented; lessons learned captured

Changelog
2025-09-01: Initial end-to-end setup completed on droplet; DNS corrected from home IP → droplet IP; Nginx installed and configured; Certbot SSL issued; auto-renew verified; documentation created.

