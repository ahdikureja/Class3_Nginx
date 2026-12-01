# Class3_Nginx
These three files are for my website.
# Deploying a Static Website on AWS EC2 with Nginx

## Project Overview

This project demonstrates how to deploy a static portfolio website on an AWS EC2 instance using Nginx as a web server. The lab explores cloud computing, secure remote access, website deployment, server configuration, file permissions, error troubleshooting, DNS and HTTPS.

The website was developed using HTML, CSS and JavaScript with the assistance of AI.

## Technologies Used

- HTML5
- CSS3
- JavaScript
- AWS EC2
- Ubuntu Server 22.04 LTS
- Nginx
- SSH and SCP
- Python 3
- Certbot and Let's Encrypt
- sslip.io

## Website Features

- Responsive green and white portfolio design
- Navigation bar and hero section
- About and projects sections
- Contact form
- Poppins heading font
- Green gradient background
- Dark mode toggle
- Persistent theme preference using localStorage
- Mobile-friendly navigation and layout

## Project Structure

```text
my-site/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── images/
│   └── logo.png
└── README.md
```

## Running the Website Locally

1. Download or clone the project.
2. Navigate to the my-site directory.
3. Open index.html in a web browser.

No additional dependencies are required.

## Task 1: Website Deployment

### 1. AWS EC2 Configuration

An EC2 instance was created using the following configuration:

| Setting | Configuration |
|---|---|
| Instance name | nginx-static-site |
| Operating system | Ubuntu Server 22.04 LTS |
| Instance type | t3.micro |
| Storage | 8 GiB gp3 |
| Key pair format | RSA (.pem) |

The security group was configured with the following inbound rules:

| Protocol | Port | Source |
|---|---|---|
| SSH | 22 | My IP |
| HTTP | 80 | Anywhere |
| HTTPS | 443 | Anywhere |

### 2. Connecting to the Server

The EC2 instance was accessed securely using SSH.

```bash
chmod 400 Nginx.pem
ssh -i Nginx.pem ubuntu@PUBLIC_IP
```

The server packages were updated before installing additional software.

```bash
sudo apt update && sudo apt upgrade -y
```

### 3. Installing Nginx

Nginx was installed and configured to start automatically.

```bash
sudo apt install nginx -y
nginx -v
sudo systemctl enable --now nginx
sudo systemctl status nginx
```

The installation was verified by accessing the default Nginx welcome page using the instance's public IPv4 address.

### 4. Managing Nginx

The following commands were used to practise managing the web server.

```bash
sudo systemctl stop nginx
sudo systemctl start nginx
sudo systemctl restart nginx
sudo systemctl reload nginx
sudo systemctl enable nginx
```

### 5. Transferring Website Files

The website files were securely transferred from the local computer to the EC2 instance using SCP.

```bash
scp -i Nginx.pem -r my-site ubuntu@PUBLIC_IP:/home/ubuntu/
```

The files were then copied into the website's web root.

```bash
sudo mkdir -p /var/www/mysite
sudo cp -r ~/my-site/* /var/www/mysite/
```

### 6. Configuring File Permissions

Ownership and permissions were configured to allow Nginx to access the website files.

```bash
sudo chown -R www-data:www-data /var/www/mysite
sudo find /var/www/mysite -type d -exec chmod 755 {} \;
sudo find /var/www/mysite -type f -exec chmod 644 {} \;
```

Directories were assigned permission 755, while files were assigned permission 644.

### 7. Nginx Server Configuration

A custom Nginx server block was created at:

```text
/etc/nginx/sites-available/mysite
```

The configuration includes gzip compression, static file caching and request handling.

```nginx
server {
    listen 80;
    server_name _;

    root /var/www/mysite;
    index index.html;

    gzip on;
    gzip_types text/css application/javascript text/plain;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~* \.(jpg|jpeg|png|gif|ico|css|js)$ {
        expires 30d;
        add_header Cache-Control "public";
    }
}
```

The configuration was enabled and tested.

```bash
sudo ln -s /etc/nginx/sites-available/mysite /etc/nginx/sites-enabled/mysite
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
```

The portfolio website was successfully deployed and accessed through the EC2 public IPv4 address.

## Error Troubleshooting

### Private Key Permission Error

During the file transfer, SSH rejected the private key because its permissions were too open.

The issue was resolved using:

```bash
chmod 400 Nginx.pem
```

### Public and Private IP Addresses

The website was initially accessed using the instance's private IPv4 address. Switching to the public IPv4 address allowed the website to be accessed through the browser.

### 502 Bad Gateway

A reverse proxy rule was introduced to simulate a backend connection failure.

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:3000;
}
```

Because no backend was running on port 3000, requests to /api/hello resulted in a 502 Bad Gateway error.

The following commands were used to investigate the issue:

```bash
sudo nginx -t
sudo systemctl status nginx
sudo tail -n 5 /var/log/nginx/error.log
sudo ss -tlnp
```

The error occurs because Nginx cannot establish a connection with the upstream backend.

A temporary Python HTTP server can resolve the issue by providing a backend response.

```bash
mkdir -p ~/api/api
echo '{"message":"hello from backend"}' > ~/api/api/hello

cd ~/api
nohup python3 -m http.server 3000 --bind 127.0.0.1 > ~/api.log 2>&1 &
```

The response can then be verified using:

```bash
curl -i http://PUBLIC_IP/api/hello
```

The temporary backend and reverse proxy configuration are removed after testing.

### HTTP Status Codes

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 301 | Moved Permanently |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |
| 502 | Bad Gateway |

## Task 2: DNS and HTTPS

The remaining portion of the lab covers securing the deployed website using a domain name and an SSL/TLS certificate.

The planned steps include:

- Allocating and associating an Elastic IP.
- Configuring a free domain using sslip.io.
- Verifying DNS resolution.
- Updating the Nginx server_name directive.
- Installing Certbot.
- Obtaining a Let's Encrypt certificate.
- Redirecting HTTP traffic to HTTPS.
- Testing automatic certificate renewal.
- Examining the TLS handshake.
- Troubleshooting HTTPS connection errors.

These steps are part of the remaining lab exercises.

## Security Considerations

- SSH access is restricted to the administrator's IP address.
- Private SSH keys must never be uploaded to GitHub.
- Website files use restricted file permissions.
- Nginx configurations are tested before being applied.
- Only required network ports are exposed.
- The contact form is a static demonstration and does not store submissions.

## AWS Resource Cleanup

After completing the deployment practice and saving the necessary project files and evidence, the EC2 instance was terminated to prevent unnecessary AWS charges.

As a result, the original public website address is no longer expected to be accessible.

## Learning Outcomes

Through this assignment, I gained practical experience with:

- Creating and managing cloud-based virtual machines.
- Connecting to remote Linux servers using SSH.
- Securely transferring files using SCP.
- Installing and configuring Nginx.
- Deploying a static website.
- Managing Linux file ownership and permissions.
- Understanding HTTP requests and responses.
- Diagnosing server errors using logs.
- Understanding reverse proxies and backend services.
- Understanding the role of DNS, HTTPS and TLS in web hosting.

## Conclusion

This assignment provided hands-on experience with deploying and managing a website in a cloud environment. It demonstrated how frontend development, Linux administration, networking and web server configuration work together to make a website publicly accessible. The troubleshooting exercises also provided insight into identifying server-side problems and applying appropriate solutions.
