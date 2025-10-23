## Part 1: Setting up FS01

Within the FS01 Console 
1. Login as local admin
2. Launch Server config tool:
        `sconfig` (it'll probably shoot you into that anyways, but just in case)
3. Configure:
* Option 8: Configure static IP address and set DNS to AD02's IP
* Option 2: Set the computer name to FS01 (restart if needed)
* Option 1: Join domain `ad.example.com` with the domain admin creds. (restart again when needed)

## Part 2: Connecting FS01 to AD02 Using RSAT
1. Open Server Manager in AD
2. Add FS01 for remote management: 
* Server Manager -> Manage -> Add servers
* Search for FS02 and add it. 
<img width="431" height="205" alt="image" src="https://github.com/user-attachments/assets/1aeb94c7-b323-4514-889e-9545f1c38b21" />
<img width="716" height="468" alt="image" src="https://github.com/user-attachments/assets/4a1b1db1-6a02-4d22-863c-e89e4cf30a3a" />


