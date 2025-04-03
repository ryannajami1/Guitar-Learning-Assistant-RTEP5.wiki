# Correct Raspberry Pi shutdown
PI SHUTDOWN (IMPORTANT!!)
DO NOT shut down the Pi by just unplugging it from power. This is fine as a one-off but in the long run it might end up breaking the filesystem. To shut the Pi down properly, in the command line, type "sudo shutdown -h now" and wait till the green light stops flashing and the red light is steady
```
sudo shutdown -h now
```