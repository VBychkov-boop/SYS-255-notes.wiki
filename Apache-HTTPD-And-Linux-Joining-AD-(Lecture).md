httpd
- Apache is a large open source umbrella project of which the HTTP server(httpd) is just a single but large component
- its free!
- Runs on Linux, but can be coerced to run on windows 

Web default root director: var/www/html
 
"tcp can be used for a more reliable data transfer"

REALMD

- It allows us to leverage AD's centralized authentication across ourLinux systems
- Each Linux system has its own local /etc/passwd and /etc/shadow

Q: What if you have 1000 servers, where Bob is the admim
- Bob is bad 
- Bob gets fired 
- You, the admin, have to go to 1000 servers and type "usermod -L bob" as root


- RealMD allows us to join Linux servers to Windows AD Domains
- You can now have a single Point of administration over all accounts for the entire AD Domain.

This weeks work
- Setup New VM: web01
- Configure httpd service
- Configure firewall 
- Join web01 to yourname.local (victoria.local)
Examine /var/logs/httpd


https://web-01/yourname/test=1 is a successful query to find logs.

