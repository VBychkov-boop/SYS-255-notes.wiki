#  DHCP + SSH + Linux permissions #
Life without DHCP
- Manual assignment of IP addresses for all servers + printers
- Some workstations don't need a static/permanent addresses
- Accounting and IP reconciliation (big spreadsheet) 
- Less auto config == More manual config



## How it works ## 
1. DHCP Discovery/Broadcast
2. DHCP server comes in: Offers an IP address- "Hey would you like this IP? *hands business card*"
3. DHCP request. Broadcast says "Yes, please!"
4. DHCP: "You've got it!" (ACK, accepted transaction) Assigns the IP to the broadcast.
DHCP Manages its own communication.

### Other keywords re: DHCP## 
**Scope**
- Range of IPs a DHCP server can lease out
_Lease_
- Temp assignment of IP for DHCP client, managed by DHCP server
- T1 = 50% of lease ; T2 = 87.5% of lease

**BOOTP**
- Older protocol  which DHCP replaces w/ extra features
 - Leases
 - Network settings/options


## DHCP Lab## 
- Install and configure the DHCP server on dhcp01
- Re-configure wks01 to be a DHCP client
- Analyze DHCP messages on the dhcp01
- Use wireshark to capture DHCP messages

## Linux File Permissions## 
Every OS has file perms, and Linux's are not that difficult 
There are 3 user based permission groups:
- First Position: Not a permission provides context pf what item is (file, DIR, symbolic link)
- Owner: Applies to the owner of it
- Group: Applies only the group that has been assigned to it
- Others: Applies t al other users and groups
There are 3 permission tyoes
- Read: allows to read file contents
- Write: allows to write and edit
- Execute

## **New commands (Linux)**## 
chmod 0-rwx (change file mod)
- modifies the permission group others by removing all of its permission types (-RWX)
- Now the owner and group have full access, and everyone else has 0% access


We can also use Binary references using 3 integers to set permission types:
- R = 4
- W - 2
- X = 1
Ex: Positions of permission groups with permission types - RWXRWXTWX
- This file permission types via binary would be 777


