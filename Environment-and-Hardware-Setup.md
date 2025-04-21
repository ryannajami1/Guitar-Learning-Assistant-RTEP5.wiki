# Prerequisites

1. Raspberry Pi :pie: 
2. Raspberry Pi Codec Zero Hat (https://www.raspberrypi.com/products/codec-zero/) :loud_sound:
3. Micro-SD Card :floppy_disk: 
4. Guitar :guitar: 
5. Laptop/ Computer :computer: 
6. Network Connection :signal_strength: 
7. Power supply :electric_plug: 
8. 1/4" Jack Cable/ Guitar Cable 
9. 1/4" Socket
10. 2 Pin Male and Female Molex Header and wire


# Setting up the Raspbian image
Credit to Giulia Lafratta 
## Download the Raspbian Imager
The link below has the guide for all platforms
https://www.raspberrypi.com/software/

Fedora linux: sudo dnf install rpi-imager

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
The Pi Codec Zero needs a slight modification to connect to the guitar input.

1. Solder a 2-pin male Molex header to the Left and Ground Aux inputs of the codec [shown in the image here](https://www.raspberrypi.com/documentation/accessories/audio.html#pinouts-4)
<img src="https://github.com/user-attachments/assets/5bbc567b-0346-41aa-a771-d29b2d290918" height=350>

2. Create the cable to connect the guitar input jack to the codec
    - Solder wires to the ground and signal connections of the 1/4" socket
    - Use heat shrink tube to protect the solder connections
    - Crimp female Molex terminals onto the ends of the wires
    - Twist the signal and ground wires wires together
    - Push the crimp terminals into female 2-pin Molex connector (make sure that the signal and ground are in the correct order)
<img src="https://github.com/user-attachments/assets/85ad74c9-edbf-4c57-bad8-38380b7aded0" height=350>

3. Plug the guitar connector into the male Molex connector on the codec
<img src="https://github.com/user-attachments/assets/ba795a01-ec4d-4ba6-8848-c699bd4690d2" height=350>

4. Mount the Codec Zero Hat onto the Pi using the headers (do this with the Pi powered off)
5. Secure the Codex Zero Hat in place using the mounting screws provided with the Hat
5. Power up the Raspberry Pi

<img src="https://github.com/user-attachments/assets/eebc4126-89b1-45b2-9803-2ba0b588f1ac" height=350>

# ALSA Setup
Edit `/boot/firmware.config.txt` and comment out the line `dtparam=audio=on` to diable the default sound card. The line should become `#dtparam=audio=on.
Then find the line `dtoverlay=vc4-kms-v3d` and edit it to `dtoverlay=vc4-kms-v3d,noaudio` to diable HDMI audio [1].

Then reboot using `sudo reboot`.

Ensure that the dependency `libalsa2-dev` is installed.
The Pi Codec Zero has a number of different sources for input and output that can be configured. 
A working ALSA configuration file that set up the Aux input and speaker output with a reasonable input level for the guitar input is included in the git repo. This is automatically installed by the `init.sh` script, but if the configuration is changed, this can be reloaded by using the command `sudo alsactl restore -f alsa_config`.

`alsamixer` can be used to adjust the configuration as needed, for example to change output volume or input level.

More details for configuring the Pi Codec Zero Hat can be [found here](https://yosora.life/projects/programming/how-to-get-the-iqaudio-codec-zero-to-work/).

[1] https://yosora.life/projects/programming/how-to-get-the-iqaudio-codec-zero-to-work/