## Looping
<img width="499" height="133" alt="image" src="https://github.com/user-attachments/assets/6dec493e-3e0a-416b-b56a-203f8b38376f" />

The following can show a sequence that shows assignment of the `$env:Path` string to the `$mypath` variable. Following this, follow the convo of the path to an array using the split operator.

## Aliasing and Get-ChildItem
To make a persistent alias used within Windows, Follow the following:
Run in Powershell
`Test-Path $PROFILE`
If it returns True, the profile exists. Otherwise, create one:
`New-Item -Path $PROFILE -ItemType File -Force`

`notepad $PROFILE`
When this file opens, type the following in the Notepad:
`Set-Alias ll Get-ChildItem
Set-Alias gs Get-Service`
Save and reload, it should be showing something like this:
<img width="842" height="340" alt="image" src="https://github.com/user-attachments/assets/365b26a8-9ea3-4600-858b-ecc4ea67ae6a" />


## Creating a Script
This part is fairly simple. Taking the list of servers and powershell files, you may wanna have windows explorer show file extensions.
type:
`mkdir scripting ; cd scripting ; notepad servers.txt`
A notepad will pop up. You can type server such as:
`champlain.edu`
`vermont.gov`
`mcsp.one`
<img width="529" height="141" alt="image" src="https://github.com/user-attachments/assets/0809829d-c73a-4626-b7f0-0988b4d778eb" />


to ping the servers, you need to go into the file and edit it. to do this;
`servers.txt`
notepad .\servers.ps1
you can paste a script similar to this:
# servers.ps1
# Read the list of servers from servers.txt
$servers = Get-Content .\servers.txt

foreach ($server in $servers) {
`    Write-Host "Pinging $server..." -ForegroundColor Cyan`
    `try {`
        `Test-Connection -ComputerName $server -Count 1 -ErrorAction Stop`
    `}`
    `catch {`
        `Write-Host "Failed to reach $server" -ForegroundColor Red`
    `}`
}

Then run script again and you're able to see ping results.
<img width="865" height="206" alt="image" src="https://github.com/user-attachments/assets/28e21eb1-04de-474f-87f3-5cc11312ac7a" />

Enable Remote PowerShell

- In order to be remote on Powershell (similar to Linux), you have to run `Enable-PSRemoting -Force` In Admin mode. After doing this, you can see the remote session from ad to wks. 

<img width="782" height="496" alt="image" src="https://github.com/user-attachments/assets/0f563d90-4990-4244-ab87-05146d62592c" />



New Terms
**array** - A data structure which is designed to store a collection of items. 
**Split** - Splits one or more strings into substrings. 