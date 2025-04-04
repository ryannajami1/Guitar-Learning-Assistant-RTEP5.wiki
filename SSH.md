# Connect to Raspberry Pi via SSH on Windows
Open powershell, enter:
```
ssh team29@team29.local
```
Then, as prompted: enter the password

## Autoconnect without needing passphrase via SSH passphrase
1. Create a keypair on your Windows machine with
   ```
   ssh-keygen -t rsa -b 4096
   ```
   When propmted where to save the key, press enter.
   When asked for passphrase, enter one if you want that.
2. Copy SSH key
   On windows powershell enter:
   ```
   Get-Content $env:USERPROFILE\.ssh\id_rsa.pub
   ```
   Copy entire reponse, including ssh-rsa
3. Connect to raspberry via ssh (ssh team29@team29.local) -> enter passphrase
4. Once logged in enter:
   ```
   mkdir -p ~/.ssh && nano ~/.ssh/authorized_keys
   ```
   Paste the copied key from your windows machine.
   Press Ctrl+X, then Y, then Enter to close & save the file
5. Ensure permissions are set correctly, run
   ```
   chmod 600 ~/.ssh/authorized_keys
   ```
   On raspberry pi
7. Logout from ssh connection with
   ```
   exit
   ```
8. Test connection without requirement of passphrase
   Connect with team29@team29.local
   This time it should not require a passphrase

# Connect via VS Code, without needing passphrase
1. Install SSH Remote connection extension
2. Open remote explorer

![image](https://github.com/user-attachments/assets/d6dce706-2fe4-4001-9961-108b6b8b89dc)

3. Add new remote

![image](https://github.com/user-attachments/assets/f6331e8b-24c2-4554-937f-89f4c1f89b6f)

4. Enter ssh address

![image](https://github.com/user-attachments/assets/6cb2e589-e0a3-46c7-a8e9-fba3519ab0db)

5. Select ssh file to update (typically the one of your desktop user, in my case Raphael Nekam)

6. Open SSH connection

![image](https://github.com/user-attachments/assets/c843c3e8-0e5d-42e6-b7c1-620a3ff5a397)

7. Select OS (Linux)

![image](https://github.com/user-attachments/assets/fa647b7c-839c-4854-bab4-b401edd2f66d)

### Get IP of Raspberry in network:
```
Resolve-DnsName team29.local

```
![image](https://github.com/user-attachments/assets/86d98ab6-b4f2-4641-b586-264ad8c3ac1f)
