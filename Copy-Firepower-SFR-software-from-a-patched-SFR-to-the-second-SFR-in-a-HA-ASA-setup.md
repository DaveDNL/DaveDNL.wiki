When you have ASA's running in a HA cluster (classic ASA) and you have to perform the installation of the SFR modules over a thin WAN connection it can take very long before you have installed and upgraded both SFR's to the correct patch level. With this article I want to show you how you can copy the patches from the SFR that was installed / patched already by means of the LAN connection between both ASA's.<br>

**Note; This method was developed by myself and officially not supported by Cisco. It has been tested with SFR versions 5.4.x and 6.1.x**<br>

### Setup the already configured/patched SFR as a SFTP server

Connect to the SFR that is already patched and running on the required patch level.<br>
Go into "expert" mode. <br>

`sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.backup`<br>
`sudo vi /etc/ssh/sshd_config`<br>

Now comment-out the following line; `;Subsystem   sftp    /usr/libexec/sftp-server`<br>
Add the following line; `Subsystem sftp internal-sftp` and write the changes to the file.<br>

Find the sshd pid; `ps -ax | grep sshd`<br>
Now kill the SSH process with `sudo kill -HUP [PID, see above step]`<br>
The SSH process will be re-spawned automatically.

### Initiate the file transfer(s)

Connect to the unpatched SFR, the base software version needs to be active. In other words, this trick will not work in the boot version.<br>
Go into "expert" mode and make sure you are in the folder /var/sf/updates<br>

`sudo sftp admin@[ip address of patched sfr]:/var/sf/updates/ .`<br>

After the file transfers have been completed, the SFR running the SFTP server needs to be restored to its original state.<br>

### Remove SFTP functionality
Connect to the SFR that is running as SFTP server and go into "expert" mode.<br>

`sudo vi /etc/ssh/sshd_config`<br>

Uncomment the line; `Subsystem   sftp    /usr/libexec/sftp-server`<br>
Remove the line; `Subsystem sftp internal-sftp` and write the changes to the file.<br>

Find the sshd pid; `ps -ax | grep sshd`<br>
Now kill the SSH process with `sudo kill -HUP [PID, see above step]`<br>
The SSH process will be re-spawned automatically.

### Installing the patches

It can be that you have to correct the file permissions on the copied patches first. This seems to be the case with SFR version 5.4.x<br>
Do this with CHOWN/CHMOD.<br>
To install patches that were copied with this method use the following command in "expert" mode;<br>

`sudo install_update.pl /var/sf/updates/Cisco_Network_Sensor_Patch-xxxxxxx.sh`<br>

!! Always follow the upgrade path recommended by Cisco !!








