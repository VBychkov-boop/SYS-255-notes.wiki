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
A - Address Record used to **resolve **a **name **to an IPV4 address (the most common record
CNAM - Canonical Name Record used to _alias _one name to another
AAAA - Address record used to resolve a name to an ipv6 address
PTR - Pointer Record used to resolve ipv4 address to a name (inverse query)
MX - Mail exchange used to identify the email servers for a domain
SRV - Service locator used to locate services such as SIP servers, Conference servers or other services


use tracrt 8.8.8.8 to troubleshoot