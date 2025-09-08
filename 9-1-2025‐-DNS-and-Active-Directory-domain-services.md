# Microsoft Active Directory 

*Core Services*
- Active Directory Domain Services (AD DS)
- DS (if DNS is not available, Microsoft will install it during the AD setup Wizard
- DHCP

*DNS* 
- DNS is everywhere, so best spend some cycles digging into it 
-  DNS Connects IPs to a network or  specific name.


*Domain is a singular concept*

DNS RECORD TYPES
A - Address Record used to resolve a name to an IPV4 address (the most common record
CNAM - Canonical Name Record used to _alias _one name to another
AAAA - Address record used to resolve a name to an ipv6 address
PTR - Pointer Record used to resolve ipv4 address to a name (inverse query)
MX - Mail exchange used to identify the email servers for a domain
SRV - Service locator used to locate services such as SIP servers, Conference servers or other services


use tracrt 8.8.8.8 to troubleshoot


LAB 02

Host + Network config

Go into Setting Network Setting -> Network and sharking Center -> Internet Protocol 4 (change network settings according to assignment)

Reminders:
Make sure to *change name* of the workstation to ad01-victoria before configuration
Make sure the firewall is running during the config of other WKs

Use "ping" and "whoami" commands within Powershell to checl the hostname and connectivity  are all good to go.

Open server manager, and go to "Manage tab" in the top right corner, and click "add roles and features"
Click "Active Directory Domain Services" (ADDS) in the features tab (dont touch defaults)
Pop up above will appear, click add eatures
Continue to the confirmation page and click "restart the destination server if automatically if require" and installation and restart will occur.

*Promotion to Domain Controller*
The server ad01-victoria needs to be set to the primary domain for the victoria.local domain.

Deployment configuration. Click "Add a new forst" and name root domain as "victoria.bychkov." Set Password and dont touch default settings.

After reboot; login as Domain Admin instead of local admin. 


"After installation and a lengthy reboot, you will find that your ad01 server's network configuration has changed somewhat. Your DNS server now points to 127.0.0.1 (which is the local loopback adapter for ad01, i.e. it’s pointing back to itself), and DNS queries not handled locally are forwarded to fw01 which will in turn forward to its DNS Server" (Joe Eastman in Lab 02)


Open DNS Manager from the server manager app. Right click field for "New Zone" use defaults and add a network ID for 10.0.5

- Forward lookup zone -> Right click victoria.local -> New Host -> Add fw01  -> Create associated pointer record (PTR) -> add host.

Add domain account and a non privledge domain user.

- AD DS -> Right click ad01 -> Active Directory Users and computers -> Users folder -> New then click "Users" (Fill out info and use -adm to differentiate between reg and admin)
- Uncheck user must change pass when setting up their password. 
- Right click on username then add to group
- control +f "Domain admins" and click check names


WKS01 join victoria.local

- CHange the preferred dns server for wk01-victoria to 10.0.5.5 
- Control panel -> Network and internet -> Network and sharking 
- Ipv4 properties

- control panel -> system and security -> change setting -> change (name + domaind) -> Click domaind > Write requested innformation

When asked for Name and pass for account w/ permission to join domain, use admin acc created on ad01. RESTART ALL!


New Tech Name

DNS; Means DOMAIN NAME SYSTEM, I imagine it as a mailman knowing all the apt numbers and knowing it to who goes where. Users of the internet use domain names IE: google, or the hostname of a device. Computers and web browsers use IP addresses- the DNS allows for input of a name. 

Active Directory; Internal DNS thats accesible only within the domain. Allows admins(of a domain) to control network pernissions, resources, etc. The active directory is used for its domain services, which is where ADDS stems from. 

