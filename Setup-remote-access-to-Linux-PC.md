1. Setup SSH server
    * On remote Linux PC, execute command 
       `sudo apt-get install openssh-server g++ gdb gdbserver`
    * Config file can be found at /etc/ssh/sshd_config

2. Test connection with PuTTY
    * Hostname or IP of the remote Linux machine 
    * Default port is 22. Can be changed in the SSH config (see above)
    * Save the session

3. Set up key based authentication
    * On remote Linux PC, execute command `ssh-keygen`
        * Refer to man page for options: https://linux.die.net/man/1/ssh-keygen
        * A passphrase can also be added for extra security
        * Default output directory is ~/.ssh
    * Install public key on machine(s)
        * On remote Linux PC, execute command `ssh-copy-id -i $HOME/.ssh/id_rsa.pub testo@192.168.137.174`
          Where the IP above is the hostname of the remote machine
        * Distribute to PC (and/or other devices) securely 
        * Use puttygen (http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) to convert the key for PuTTY
        * In putty, load the saved session.
        * Go down to Connection > SSH > Auth. Click [Browse] and select the private key generated using puttygen
        * Save as a new session and test connection
    * Disable password logon
        * On remote Linux PC, execute command `sudo pico /etc/ssh/sshd_config`
        * Make the following edit:
 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/Cams-Branch/Resources/Wiki_Images/Remote_access-3.png) 

        * Save then restart ssh service with sudo service ssh restart
        * To test: Load the original session (with no ssh key). You should not be able to connect. 

4. Opening the connection to The Internet
    * Forward the SSH port on the router the remote machine is connected to. Guide: https://portforward.com. Check: http://www.canyouseeme.org/ 
    * Know the public IP of the router
    * Change hostname in PuTTY to the public IP
    * Save session and test connection 

5. A DDNS can also be used if necessary. For this project we used no-ip.com. Follow the guides on their site (or whichever DDNS service you choose, if you choose to use one) on how to set up the DDNS service.
