# Add new WiFi credentials to Raspberry
This could be convenient to access the raspberry from your home network, without needing to connect it to your router via LAN

1. Connect to raspberry via ssh (team29@team29.local)
2. Open network manager ui
   ```
   sudo nmtui
   ```
   This should open an interface:

![image](https://github.com/user-attachments/assets/5574c317-ff2d-4ed9-abcf-220e2218394d)

3. Edit connection -> Add

![image](https://github.com/user-attachments/assets/b774c694-4284-44f2-a9ad-1ef582f04264)

4. Choose WiFi

![image](https://github.com/user-attachments/assets/2d8f5437-0bcb-4745-8599-c9667643b9b1)

5. Enter details
   Profile name -> e.g. your name (just a label for the connection)
   SSID -> Network name
   Security -> Most likely WPA & WPA2 Personal
   Password
   -> Keep the rest free
6. Press okay, then back, then ok
7. Reboot likely needed to confirm changes
   ```
   sudo reboot
   ```