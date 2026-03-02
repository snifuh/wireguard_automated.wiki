Welcome to the wireguard_automated wiki!
CHECK OUT AND DOWNLOAD WIREGUARD HERE: https://www.wireguard.com/

This batch script was made so you dont have to manually start each profile each time you boot up your pc, this script will automatically do it for you!

Installation Steps:

There are 3 scripts in the folder, a setup script, a vpn script and a disable script.

1st step: Set up wireguard VPN on your host machine, in my case its a raspberry pi 4, then if its done, copy the config file from your host machine to the machine you want to use the vpn on. Make sure to put this config file in the wireguard_automated folder

2nd step: Download wireguard from the official site linked above

3rd step: Download the wireguard automated rar file, make sure to unzip it in the documents folder to avoid problems

4th step: Run the setup script, this script will add wireguard to the system variables, and it will create a new task in task scheduler that will run the VPN script on boot with admin privilages

5th step: Either run the VPN script manually from the folder, or reboot your computer, the script will start automatically when you log in

Once the VPN script starts, it will start to ping the local IP variable, if the host does not respond (in my case, if the PI is unplugged) the script will say so and it will exit and it wont run again until the next boot
If the host is up, the script will attempt to use the config file in the folder to connect to the host via the wireguard GUI, it wont open the GUI but it will connect, to deactivate it you can just open the wireguard GUI and deactivate it

NOTE: MAKE SURE TO CHANGE THE LOCAL IP IN THE VPN SCRIPT TO YOUR HOSTS LOCAL IP, YOU CAN FIND THE LOCAL IP OF YOUR HOST BY LOGGING INTO THE ROUTER AND CHECKING ALL THE CONNECTED DEVICES
NOTE 2: RUN THE DISABLE.BAT SCRIPT TO PREVENT THE SCRIPT FROM RUNNING ON BOOT

The idea for this tool was mine, the script was written by chatgpt

NOTE: could contain bad code, gonna be testing it soon to fix the bugs!