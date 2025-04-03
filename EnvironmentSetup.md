# Prerequisites

1. Network Connection :signal_strength: 
2. Raspberry Pi :pie: 
4. Micro-SD Card :card_file_box: 
3. Laptop/ Computer :computer: 
4. Guitar :guitar: 
5. 1/4" Jack Cable/ Guitar Cable :electric_plug: 
6. 1/4" Socket
7. 2 Pin Female Molex Header and wire
9. Raspberry Pi Codec Zero (https://www.raspberrypi.com/products/codec-zero/)

# Setting up the Raspbian image
Credit to Giulia Lafratta 
## Download the Raspbian Imager
The link below has the guide for all platforms
https://www.raspberrypi.com/software/

Fadora linux: sudo dnf install rpi-imager

## Using the Imager
Plug in SD card into your laptop (in the appropriate slot or using a USB adapter)
With Raspberry Pi Imager open, in ''Choose Device'' select your Raspberry Pi model, in ''Choose OS'' select Raspberry Pi OS (make sure it's Debian Bookworm and not the legacy one) >> Next

You will be prompted with an option to Edit settings. By selecting this, you can enable SSH, set username & password and set up network connection. You can also do this manually upon booting, but by setting up with Raspberry Pi Imager the Raspberry Pi will be ready for use as soon as you boot it for the first time. With Raspberry Pi imager, in the appropriate boxes:
        Set a unique hostname (not pi/raspberry pi!!!)
        Set a unique username (again not pi/raspberry pi!!!)
        Set a unique password (not raspberry!!!)
        Enter preferred SSID and password (ask assistants if you want to configure the hidden network in Room 509) 
        To enable SSH, click on the ''Services'' tab at the top of the window and check ''Enable SSH'' box, and password authentication
   
## Booting Up the Pi 
When SD card is flashed, remove from slot/USB adapter and plug into Raspberry pi when it is not connected to power
Plug Raspberry Pi into power, the PI is booted when a green light is on. You can also connect it to a monitor through one of the HDMI3 ports 
    
### Extra info for UofG ENG5220 Labs
If using hidden network in room 509, you can find Pi IP address by looking at the monitor by the entrance (picture attached). If your Pi is correctly connected to the network, a line containing "DHCPREQUEST" will appear which has your IP address and your Pi's hostname in parentheses (this is why it's important to have a unique one)

# Hardware setup
1. Slot the Codec Zero hat onto the Pi
2. Create the guitar to codec connector
    Solder wires to the ground and signal connections of the 1/4" socket. Insulate the solder points. Then connect the other ends of the wires to the female 2-pin Molex connector.
3. Plug the guitar connector into the codecs male molex port


