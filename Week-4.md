# ## DHCP + SSH + Linux permissions## #
Life without DHCP
- Manual assignment of IP addresses for all servers + printers
- Some workstations don't need a static/permanent addresses
- Accounting and IP reconciliation (big spreadsheet) 
- Less auto config == More manual config



## How it works ## 
1. DHCP Discovery/Broadcast
2. DHCP server comes in: Offers an IP address- "Hey would you like this IP? *hands business card*"
3. DHCP request. Broadcast says "Yes, please!"
4. DHCP: "You've got it!" Assigns the IP to the broadcast.
DHCP Manages its own communication.

