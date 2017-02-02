1. Ensure Visual Studio 15 is installed
2. Install the Linux extension: https://marketplace.visualstudio.com/items?itemName=VisualCPPTeam.VisualCforLinuxDevelopment
3. Configure remote connection in VS by going to Debug > Options > Cross Platform > Connection Manager. Set up with the same settings as putty (Hostname & port #). Don’t forget to choose the SSH key if necessary:
 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/VS_add_connection.PNG)
 * The key can be found in the keepass file under SIT302-CAN_Gate/Resources/Keys/netbook.kdbx, as an attachment named "id_rsa" to the 'netbook login' entry. A password to the keepass file can be distributed upon request.
4. Start a new project from templates. Look for something like Other Languages > Visual C++> Cross Platform > Linux (the menus might have a slight different composition). Select Console Application. Should look similar to this:
 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/Remote_access-1.png)

Code has been added so the program does something. The right drop-down needs to be set to the correct architecture (of the remote machine), in this case x86. This extension also supports x64 and ARM. The left drop-down may also need to be changed to Release.
### Building on remote machine
5. Go to Project > [project] properties (Recommend changing the Remote Root Directory. This is where the project will be located on the remote machine when it builds.):
 ![](https://github.com/bushman-rick/SIT302-CAN_Gate/blob/master/Resources/Wiki_Images/Remote_access-2.png)
6. Hit build (Shift + F6). Check ~/home/testo/projects for project file via putty.
7. Compile the code using gcc for C or g++ for C++
8. Finally, run the code to see if it works.
