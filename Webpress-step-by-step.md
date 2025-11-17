https://www.tothenew.com/blog/setting-up-wordpress-website-on-windows-server-2022-with-iis/


Prerequisites:

* A Windows Server 2022 machine with administrative access.
* MySQL Installer
* PhP (Non Thread Safe version)
* Microsoft Visual C++ redistributable
* WordPress

_**The step by step solution**_

**Step 1: Open Server Manager and select manage > Add roles and features**

- Select Add Roles and Features -> Role based or feature based installation and click next 
- In roles selection, Select Web Server (IIS) and click next. 
- In the role services selection, ensure the following services are select: 
<img width="691" height="387" alt="image" src="https://github.com/user-attachments/assets/9ca991ba-887e-484a-955b-92e4baa6f48a" />
<img width="691" height="387" alt="image" src="https://github.com/user-attachments/assets/c096d87c-7b3d-4ea6-9548-d13b2dbe5d2a" />

- Click next, then install
- Verify Installation by visiting localhost, you will see the default page of IIS (might be oudated lol)
<img width="691" height="387" alt="image" src="https://github.com/user-attachments/assets/af5d74cf-0f7c-4305-9d22-97d1febcfc81" />


**Step 2: Install Microsoft Visual C++ Redistributable version **
- Download the latest version of Microsoft Visual C++ https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170
- Applications that are built using Microsoft C and C++ tools require Visual C++ 
- For wordpress, it is required by various dependencies, including PHP extensions, database servers, and web server component so function properly.

**Step 3: Install PHP**
- Download the latest Non-Thread safe PHP version https://windows.php.net/download
- Extract the ZIP file to c:\php
- Add C\:PHP to the systems path enviornment variable.
- Right-click This PC -> Properties -> Advanced system settings.
- Click environment variables, the find path variable in the system variable ssection and click edit
- Click new and add C:\php
<img width="691" height="387" alt="image" src="https://github.com/user-attachments/assets/f13b04b5-2ef4-462b-90fe-305220dbbac8" />
- Rename the php.ini-production file name to php.ini

**Step 4; Configure PHP for Wordpress**
- Open C:\php\php.ubu file in a text editor.
- Uncomment and change the following values
`cgi.force_redirect = 0
cgi.fix_pathinfo = 1
fastcgi.impersonate = 1
fastcgi.logging = 0
extension=mysqli
extension=pdo_mysql`

**Step 5: Configure IIS for PHP **

_A) Handler Mapping_
 - Open IIS manager
 - Select your server in the left panel
 - Double-click handler mappings
 - Click add module mapping in the actions pane 
 - Set the Request path to *.php, Mpdule to FastCgiModule, Executable to C:\pph\php-cgi.exe to any name to it
_B) Default Document:_
 - Click on the Default Documents option.
 - Add default.php and index.php


**Step 6: Create and configure the IIS Application pool**
_A) Creating new application Pool_
- Right click on the "Applications Pools"
- Click on the "Add application pool" window
_B) Configure the application pool_
- In the app pools list, find the newly created application pool WordPress.
- Right-click on it and select "Set Application Pool Defaults"
- Click on ApplicationPoolIdentity > Custom Account > Set credentials (put creds in doc) > Provide the Username and password of the administrator.
_C)  Change Application pool for default web site_
- Click on default Web Site.
- Right-Click on the basic setting under edit site at the extreme right.
- Select the application pools that we created earlier i.e WordPress.
<img width="691" height="387" alt="image" src="https://github.com/user-attachments/assets/49557232-b4f4-4f99-9b63-4a18dcb41ac2" />

**Step 7: Install MYSQL**
- Download the MYSQL installer https://dev.mysql.com/downloads/installer/
- Run the installer and choose the server and Workbench option
- Follow the prompts to complete installation, and set a root password when prompted.
- once installed, open the MYSQL WorkBench to create a database for wordpress, and grant all privilges to the root user.


Note: 

You can use the mysql cli commands to create the database
You can creat a new user for wordpress, however I (in article) will be using the root user only.

**Step 8: download and configure wordpress**
- Download the latest version of WordPress from here https://wordpress.org/download/
- Extract the ZIP file to C:\inetpub\wwwroot\wordpress.
- Rename the wp-config-sample.php to wp.config.php
- Open the wp-config.php file in a text editor and provide the database details (example under)
<img width="691" height="387" alt="image" src="https://github.com/user-attachments/assets/67857298-3a75-4d4f-8403-4cca5b7ffcc8" />

**Step 9: Set up Wordpress **
- Open a web browser and navigate to http://localhost/wp-config/install.php
<img width="691" height="387" alt="image" src="https://github.com/user-attachments/assets/13ca0084-9186-400c-a0ef-8f41102f66b2" />

- Fill in all the details and click on Install Wordpress

<img width="691" height="387" alt="image" src="https://github.com/user-attachments/assets/14065b98-d98a-4154-86cd-f745264ced68" />
<img width="691" height="387" alt="image" src="https://github.com/user-attachments/assets/03d67c47-000f-41c5-b0d6-6529e49f80f7" />

**Step 10: Accessing the Website**
- Access the admin panel using loclahost/wordpress/wp-admin
- You can access the website using <server-ip>/wordpress


https://www.upguard.com/blog/10-steps-for-improving-iis-security
Securing and Hardening IIS 



