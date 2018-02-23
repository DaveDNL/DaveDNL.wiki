Upgrading the SFR's from the base version to the required patch level can be performed by means of the Firepower Management Center (FMC). The downside of using the FMC is that locations with limited bandwidth will experience a poor performance since the line gets flooded with update traffic. This wiki describes an upgrade method that makes use of the CLI and enables the engineer to limit the bandwidth usage of the software download.<br>

**Note; This method was developed by myself and officially not supported by Cisco. It has been tested with SFR versions 5.4.x and 6.1.x**<br>

### Before you get started
* A HTTP server that offers the base SFR version; asasfr-sys-6.1.0-330.pkg
* A Linux jumphost with RSync and Screen.
* SSH Access to the SFR directly (typically from a jumphost).
* The file asasfr-5500x-boot-6.1.0-330.img is present on disk0:/ of the ASA

If you run an ASA in cluster mode (HA), the SFR modules are monitored by the ASA and participate in the cluster. Meaning in case of a reboot or failure of the SFR, the ASA will perform a fail-over.<br>
If you want to prevent a fail-over during the upgrade process, the SFR modules should be taken out of fail-over monitoring.<br>
<br>

`!`<br>
`conf t`<br>
`no monitor-interface service-module`<br>

### Start the install of the SFR
Issue the following commands;<br>

`sw-module module sfr recover configure image disk0:/asasfr-5500x-boot-6.1.0-330.img`<br>
`sw-module module sfr recover boot`<br>

With the commands below you can keep an eye on the boot process;<br>

`debug module-boot`<br>
`show module sfr log console`<br>

This gives output of the SFR console.<br>
Once the boot sequence has been completed connect to the SFR by issuing;<br>

`session sfr console`<br>

Once connected to the SFR issue the "setup" command and answer the on-screen questions<br>
After all setup questions have been answered, the module is now operational and ready for further installation.<br>Start the installation with the following command;<br>

`system install noconfirm http://[ip address of http server]/sfr-install/asasfr-sys-6.1.0-330.pkg`<br>

If you want to prevent this traffic from flooding your line and limit bandwidth you can make use of a module on your webserver.<br>

With Apache there is the module called "[mod_ratelimit](https://httpd.apache.org/docs/trunk/mod/mod_ratelimit.html)".<br>
If you rather use Nginx you can use the module "[ngx_http_limit_req_module](http://nginx.org/en/docs/http/ngx_http_limit_req_module.html)"<br>

The folder sfr-install has a rate-limit of 60 Kbps to prevent flooding the WAN connection. Therefor the system installation will take approx. 6 hours. When the software has been downloaded the SFR module will reboot.<br>

### Configure the base version

Once the SFR went through the system install and the reboot you will have to reconnect to the SFR by making use of the console connection. For this you need to be connected to the ASA. Issue the following command;<br>

`session sfr console`<br>

After successfully connecting, you first have to scroll through the EULA.
In the end you have to accept the EULA by typing "yes". This leads to the setup (once more) of the SFR.<br>

Once all setup questions have been answered you can directly connect to the SFR.<br>

### Download the software to the SFR

This procedure is using RSync for downloading the software from the jumphost and "Screen" for spawning a virtual terminal. By using "Screen" the SSH session with the SFR stays open even if the session to the jumphost breaks / gets disconnected.<br>

To be able to use RSync you need to enter the "Expert" mode of the SFR.<br>
The following steps will guide you through the download process.<br>

-	Start an SSH session to your jumphost.
-	Launch "screen" by typing screen. Your session gets refreshed and you are now in the virtual terminal. You can recognize this because of the system load status line in the bottom of the screen.
-	From the virtual terminal launch a SSH session to the SFR that you are going to upgrade.
-	Enter Expert mode by typing "expert".<br>

Now start the RSync download of the (first) patch with the following command;<br>

`sudo rsync --bwlimit=60 --progress --append --partial [username]@[ip address jumphost]:/var/www/html/software/Cisco_Network_Sensor_Patch-6.1.0.5-45.sh /var/sf/updates/`<br>

The "- - bwlimit" option is the bandwidth limitation in kbytes per second.<br>
1 Megabit/s = 125 Kilobytes per second.<br>

Use "--append --partial" in case of an unstable connection. These options will keep partially transferred files and continue the download.<br>

After providing the admin password of the SFR and your own password of the jumphost, the download should start. You can detach from your current virtual terminal by pressing CTRL-A-D without interrupting the download process.<br>

By typing "Screen -R" you can resume the session to check progress of the download. Downloading patch 6.1.0.5 with a "bwlimit" of 60 should take approx. 5,5 hours.<br>

### Install the updates
After adoption of the SFR in the FMC and a successful push of the policy the patch(es) can be installed. Take into account that installing a patch will end with an automatic reboot of the SFR.<br>
Follow these steps;

* Connect to the SFR.<br>
* Go in Expert mode on the SFR by typing "expert".<br>
* Use the following command to start the update;<br>

`sudo install_update.pl /var/sf/updates/Cisco_Network_Sensor_Patch-6.1.0.5-45.sh`

The update takes approx. 1 hour.<br>
Once the installation is complete, the SFR has been rebooted. During the upgrade the screen can stay black / show no output for a very long time. This is normal!
After reconnecting to the SFR you should see that the patch level is now version 6.1.0.5<br>

If you took the SFRs out of fail-over monitoring (in case of HA setup) don't forget to undo this.






















