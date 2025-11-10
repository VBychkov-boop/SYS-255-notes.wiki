# Linux Assessment Research


To join AD FOLLOW THIS:
https://github.com/VBychkov-boop/SYS-255-notes/wiki/Linux-Domain

## For this lab i'll be using Ghost On Apache.

## System Setup

First I'll need to install the required packages.

`sudo apt update -y`
`sudo dnf install -y httpd php php-cli php-zip php-xml php-gd php-mbstring unzip wget`


Enable and continue to start apache:

`sudo systemctl enable --now httpd`

`sudo firewall-cmd --add-service=http ==permanent`

`sudo firewall-cmd --reload`

Downloading and Deploying Grav
`cd /tmp`

`wget https://getgrav.org/download/core/grav-admin/latest -O grav.zip`

`sudo unzip grav.zip -d /var/www/html/`

`sudo mv /var/www/html/grav-admin /var/www/html/grav`

`sudo chown -R apache:apache /var/www/html/grav`

`sudo chmod -R 755 /var/www/html/grav`

Configuring Apache Host
`sudo nano /etc/httpd/conf.d/grav.conf`

Continuing:
`<VirtualHost *:80>`

    `ServerName blog.corp.example.com`

    `DocumentRoot /var/www/html/grav`

    `<Directory /var/www/html/grav>`

        `AllowOverride All`

        `Require all granted`

    `</Directory>`

    `ErrorLog /var/log/httpd/grav_error.log`

    `CustomLog /var/log/httpd/grav_access.log combined`

`</VirtualHost>`

Enable .gtaccess support and restart Apache

`sudo sed -i 's/AllowOverride None/AllowOverride All/' /etc/httpd/conf/httpd.conf`

`sudo systemctl restart httpd`



Accessing it

http://10.0.5.8

Setup a Grav page and create an admin user

Logging into the panel:
http://<your-server-ip>/admin


My references: 
https://github.com/getgrav/grav?tab=readme-ov-file
https://learn.getgrav.org/17



