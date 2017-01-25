In order to run the infotainment prototype on boot and to monitor the service all that needs to be done is download the infotainment.service script and place it in the /etc/systemd/system directory. Ensure that it points to the correct directory and filename on your system in ExecStart, in this case the systemd script points to /srv/Infotainment/Infotainment.out

![systemd service](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/Simon's-Branch/Resources/Wiki_Images/systemdservice.png)

The next step is to run the commands:

```
sudo systemctl enable infotainment.service
sudo systemctl start infotainment.service
```

From there it is possible to observe that the service is running with the command:

```
sudo service infotainment status
```

![systemd running](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/Simon's-Branch/Resources/Wiki_Images/systemdrunning.png)

**important** it is necessary to have the RestartSec=3 in the script or else the service won't run on boot because of repeat requests.

To disable the infotainment.service all that needs to be done is run these commands:

```
sudo systemctl stop infotainment.service
sudo systemctl disable infotainment.service
```

For further information and troubleshooting consult systemd man pages
