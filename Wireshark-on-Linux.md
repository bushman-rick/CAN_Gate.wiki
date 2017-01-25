Installing and configuring Wireshark on Linux is fairly straight forward. Wireshark is available in the Ubuntu Universe Repository, meaning it's available through a simple 

'''sudo apt-get install wireshark'''

It is recommended by the wireshark developers to not run the entire application as root for security reasons (https://wiki.wireshark.org/CaptureSetup/CapturePrivileges). Therefore a few extra steps are required in order for a regular user to capture traffic:

'''
sudo apt-get install wireshark
sudo dpkg-reconfigure wireshark-common 
sudo usermod -a -G wireshark $USER
'''

Then all that is required is to logout and log back in and it should all be functioning.