Recently I purchased a new access point from Ubiquiti, [the AP AC LR](https://www.ubnt.com/unifi/unifi-ap-ac-lr/). This great WiFi Access Point can be installed without controller but it is nicer to have the controller running. Especially useful for when it comes to collecting statistics of your WiFi and also nice to have when you want to enable the Guest WiFi portal. This is a “how-to” for installing the controller.

My machine is running Debian 8.<br>
### Prepping your system
Logon to your machine and elevate to Root.

Add the following sources to your sources.list (/etc/apt/sources.list);<br>

`deb http://www.ubnt.com/downloads/unifi/debian stable ubiquiti`<br>
`deb http://downloads-distro.mongodb.org/repo/debian-sysvinit dist 10gen`<br>

Now edit your "sources.list" and add the Ubiquiti GPG keys;<br>

`apt-key adv --keyserver keyserver.ubuntu.com --recv C0A52C50`<br>
`apt-key adv --keyserver keyserver.ubuntu.com --recv 7F0CEB10`<br>

First you need to add webupd8team Java PPA repository to your system. Create a new ppa file /etc/apt/sources.list.d/java-8-debian.list in text editor and add the following content to it;

`deb http://ppa.launchpad.net/webupd8team/java/ubuntu trusty main`<br>
`deb-src http://ppa.launchpad.net/webupd8team/java/ubuntu trusty main`<br>

Import the GPG key to your system to validate packages;<br>

`apt-key adv --keyserver keyserver.ubuntu.com --recv-keys EEA14886`

Now use the following commands to update apt cache and install Java 8.<br>

`apt-get update`<br>
`apt-get install oracle-java8-installer`<br>

At this stage you have successfully installed oracle Java on your Debian system.
### Test the Java install
Let’s use following command to verify installed version of Java on your system;<br>

`dave@srv01:~ java -version`<br>
`java version "1.8.0_91"`<br>
`Java(TM) SE Runtime Environment (build 1.8.0_91-b14)`<br>
`Java HotSpot(TM) 64-Bit Server VM (build 25.91-b14, mixed mode)`<br>

### Installing the Unifi Controller
Now it is time to install the Unifi controller.<br>

`apt-get install unifi`<br>

After the installer finished we have to stop the service;<br>

`systemctl stop unifi`<br>

Check what the path is to your Java environment. Mine was installed under /usr/lib/jvm/java-8-oracle
Copy the systemd init file to the following directory to customize it;<br>

`cp /lib/systemd/system/unifi.service /etc/systemd/system/`

Now we are going to edit the file /etc/systemd/system/unifi.service<br>
Under [Service], add the following line (make sure you use the correct path!);<br>

`Environment=JAVA_HOME=/usr/lib/jvm/java-8-oracle`<br>

After saving your changes: `systemctl daemon-reload`<br>
Perform a reboot of the machine. Once the machine is back, check the status of the Unifi service with `systemctl status unifi`<br>

After a few minutyes you should be able to open the webgui in a browser; https://ip-address:8443

