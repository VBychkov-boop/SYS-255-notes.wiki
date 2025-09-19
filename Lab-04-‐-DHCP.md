- This lab shows how to manually configure an IP address and how DHCP works.



## Disable IE Enhancement Security Configuration

- Go to your AD01 server. Go to Server Manager -> "IE Enhancement Security Configuration" -> Off 
<img width="623" height="507" alt="image" src="https://github.com/user-attachments/assets/e10bdb75-0bff-4131-9df4-c53708661b9f" />


Click both off and click "Learn more" to immedietly get to Internet Explorer
<img width="427" height="376" alt="image" src="https://github.com/user-attachments/assets/f0939d70-3fc1-4171-8a87-06b9a13156b6" />


Run PuTTY 
<img width="569" height="527" alt="image" src="https://github.com/user-attachments/assets/4db9f28b-fb69-450b-a570-3a1e5cb80d1d" />
Use command "sudo dnf install -y dhcp-server





Put in your host name within PuTTY. Don't change port or anything else. Press Load. (Since i screwed up all my host names, i can check in Server Manager -> DNS -> forward lookup)

<img width="716" height="474" alt="image" src="https://github.com/user-attachments/assets/88a4408a-f5bb-4c24-9fc8-5b6e3c75dc6d" />



<img width="628" height="373" alt="image" src="https://github.com/user-attachments/assets/6a1cbeaf-ae45-4841-810b-961113e7a115" />
<img width="794" height="93" alt="image" src="https://github.com/user-attachments/assets/0fe7bf25-0f70-421a-a96f-2eff2f528fc8" />
Type in this code very carefully

Dont forget to open with { and close } when inputting all the information regarding subnetting and IP information. 
<img width="632" height="255" alt="image" src="https://github.com/user-attachments/assets/dcbab596-2ab0-4820-a3f8-d1594593f40b" />


```bash
to leave insert mode, i can press exit or shift :   
```