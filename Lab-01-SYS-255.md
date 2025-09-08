Welcome to the SYS-255-notes wiki!

Go to the "Hardware" then Network device. Switch it to WAN. Do it for both Networks tabs.


****Assigning IP's****
- Using option 2 Within the menu, continue to configure the IPV4 adress for WAN. Say no the DHCP, since we are manually assinging IPs. For the WAN, I used my IP given to me which was 10.0.17.103 with the upstream gateway of 10.0.17.2 (Which is also the IPv4 name server). Dont configure ipv6 right now, and "n" to HTTP.

Follow the same steps for LAN, assigning 10.0.5.2/24. No upstream gateway.

**Moving onto the WK**
Once the WK is working, launch the web console, go to setting and  change the PC name. Mine was changed to wks01-victoria. Then continue to add a new local admin user (Aside from champuser)
Launching the local user manager > Users > Add new user > Password never expires.
(i added -loc to my name so i know it is a local account)
Click "Properties" of the new user, make the user a member of "Users". Write "administrators" in the box that appears. Save, log in and out as the new admin user.

**Configure the IPV4 Setings on workstation**
Control Panel  -> Network and Internet -> Network and Sharing Center
Ethernet Properties -> Ipv4 Properties -> Internet Protocol V4
Manually enter all IP adresses (Gateway, IP, Subnet etc)


New Terms for me 

- Before this lab I didnt know how to edit a workstation IP manually. I managed to find my way around the control panel and also with the help of google. 
- PfSense was unfamiliar to me as well. I explored the website but didnt really touch any of the setting while setting it up because if its not broken, dont fix it. Its an open source router service from what I understand.