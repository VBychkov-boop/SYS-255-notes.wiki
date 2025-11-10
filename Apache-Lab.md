
<img width="764" height="31" alt="image" src="https://github.com/user-attachments/assets/3e646051-d36b-4955-aa43-ba4f59e68d95" />
ssh through this name 



`sudo dnf install bind-utils` in order to use nslookup.




Install Apache HTTP Server
Apache is provided through the httpd package, download it.

`sudo dnf install httpd -y`

Starting and enable the service
Start Apache 
`sudo systemctl start httpd`
Enable Apache to start on boot
`sudo systemctl enable httpd`

check if its running
`sudo systemctl status httpd`


Configure the firewall

Allow HTTP traffic (port 80)
`sudo firewall-cmd --permanent --add-service=https`
Then HTTPS traffic(port 445)

`sudo firewall -cmd --permanent --add-service=https`

Reload firewall to apply
`sudo firewall-cmd --reload`

Test Apache Installation

Open Chrome (or any web browser) and navigate to the server IP:
`http://your-server-ip`
(Dont use https, it wont work.)

Or 
type in terminal
curl http://localhost



