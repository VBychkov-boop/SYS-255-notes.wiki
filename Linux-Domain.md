Shows all needed commands to join a Rocky Linux machine to an AD with realmd.

Install:

`sudo dnf install realmd oddjob oddjob-mkhomedir adcli samba-common-tools krb5-workstation`

Discover the domain to verify connection
`sudo realm discover victoria.local`

Join domain

Join the Rocky Linux machine to the AD:
`sudo realm join --user=Victoria.bychkov-adm@victoria.local victoria.local`
login as per usual.

Verification
You can verify through entering AD and checking to computers.
<img width="752" height="472" alt="image" src="https://github.com/user-attachments/assets/15b02a49-e8ff-4bc9-9af4-177814db860d" />


