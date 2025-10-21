
The DHCP server had a catastrophic failure, having been stolen from the server room!

VIP user’s workstation is unable to login to the domain.  Alice, the CIO, is very concerned and she needs it taken care of ASAP TODAY!!

Alice wants the DHCP deployed now on the Windows Member Server, and it needs to work exactly the same way as the old DHCP server.

Hints on a nearby sticky note: Temporarily assign static IP address. Server role on FS01. Remote Management feature to manage FS01.



First, I need to make sure my workstation has a static IP for the meantime so we are able to use it.

Next, we go into our AD (Active Directory) and go to our server manager tab.


- Now we have to make a dhcp server on fs01.
Go to server manager > manage > Add Roles and Features > server selection, select your fs01 > Server Roles check "DHCP Server" so we can install it. then install

 - Install DHCP Server tools on ad SERVER through features through the add roles and f
features.


- GO into FS, then type into  `Get-DhcpServerInDC `

Add-DhcpServerv4Scope -Name "workstations" -StartRange 10.0.5.150 -EndRange 10.0.5.175 -SubnetMask 255.255.255.0


Once this command goes through, go into AD into DHCP tab click on fs01 and go into the DHCP manager (right click) 


fs01-victoria.local ?IPv4 > Right click 'server options' > Configure options > Add a 003 router

- Once thats added, configure it. Right click on router, go to properties, and add the IP of your DNS server. 10.0.5.2 and apply.