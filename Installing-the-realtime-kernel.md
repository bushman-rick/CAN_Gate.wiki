# Install the realtime kernel  

* For reference: https://wiki.ubuntu.com/RealTime

* For this install, follow: https://web.archive.org/web/20170121031345/https://ubuntuforums.org/showthread.php?t=2273355 
    * Many steps so only notes made where required.

* The following kernel was used for this project: https://www.kernel.org/pub/linux/kernel/v4.x/linux-4.8.11.tar.gz

* RT kernel: https://www.kernel.org/pub/linux/kernel/projects/rt/4.8/patch-4.8.11-rt7.patch.gz 
    * Note: Same version number. 

* Use `apt-get` for `make` & `libssl-dev`
    * At least, that was required in this case. Some errors may occur due to not having the right package(s) installed. If the next step returns errors, this could be the cause.

* `make –j3` Takes a while. Leave it to run overnight.

* After following the last few steps (verify, install, reboot) select Ubuntu advance options (or something like that) with grub on the next boot. System will boot the chosen OS. After boot, notice `SMP PREEMPT RT`:
![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/Cams-Branch/Resources/Wiki_Images/RT-1.png)
 
Note SMP PREEMPT RT
* Edit the grub config so the machine boots automatically to the RT kernel:
  * `sudo pico /etc/default/grub`
  * Edit the highlighted line: 

 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/Cams-Branch/Resources/Wiki_Images/RT-2.png)
  * Save changes and update grub: `sudo update-grub`
