# AWS EC2 Web Server with Nginx and Security Groups

## What I built
- An Ubuntu EC2 instance (t3.micro) in ap-south-1 (Mumbai)
- Connected over SSH using a key pair, from an IAM user (not the root account)
- Installed and ran Nginx as a web server
- Opened inbound HTTP (port 80) in the Security Group to serve the default page

## Steps
1. Launched an Ubuntu EC2 instance and connected with `ssh -i key.pem ubuntu@PUBLIC_IP`
2. Checked server health: `uptime`, `top`, `df -h`, `free -m`
3. Installed Nginx: `sudo apt update` then `sudo apt install nginx -y`
4. Checked the service: `sudo systemctl status nginx`
5. Opened the Public IP in a browser and saw the "Welcome to nginx!" page
6. Watched requests live: `sudo tail -f /var/log/nginx/access.log`

## Log status codes I saw
- 200: page served successfully
- 304: browser used its cached copy (not modified)
- 404: file not found (for example /favicon.ico or a wrong URL)

## Security Group test
Removed the port 80 inbound rule and the page stopped loading. Added the rule back and it worked again. This is the first thing I check when a website does not open.

## Troubleshooting checklist (website not opening)
1. Instance is in Running state
2. Nginx is active: `sudo systemctl status nginx`
3. Security Group allows inbound port 80
4. Using the correct Public IP (it changes after stop/start)

## What I learned
- How EC2, key pairs and Security Groups work together
- Basic Linux health commands and reading Nginx access logs
- A Public IP changes after an instance is stopped and started

## Screenshots
![EC2 running](screenshots/01-ec2-running.png)
![SSH login](screenshots/02-ssh-login.png)
![Nginx status](screenshots/03-nginx-status.png)
![Access log](screenshots/04-access-log.png)
![Security Group](screenshots/05-security-group.png)
![Nginx in browser](screenshots/06-nginx-browser.png)
