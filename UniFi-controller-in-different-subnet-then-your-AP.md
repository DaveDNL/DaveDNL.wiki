After my previous post, "[How to run the Unifi Controller on Debian 8](https://github.com/DaveDNL/DaveDNL/wiki/How-to-run-the-Unifi-Controller-on-Debian-8)", I have received some questions about setting up the controller in one IP subnet and having the AP in a different subnet and how to do this. The good news is that it is possible and it is pretty straight forward to. Ubiquiti calls this “L3-adoption”.<br>

### Requirement

To make this work you need to be able to SSH to the AP and you need access to the Unifi controller with your browser. There are a few more requirements;<br>
* The AP is running the same firmware as the controller. When this is not the case you can upgrade the firmware of your AP by following [this link.](https://help.ubnt.com/hc/en-us/articles/204910064-UniFi-Upgrading-firmware-image-via-SSH)<br>

* The AP needs to be in factory default state. If it is already configured you can set it to factory default by connecting to the AP through SSH. Type the following command to bring the AP to factory default: `syswrapper.sh restore-default`<br>

Your SSH session will get disconnected, when it performed the reboot simply re-connect.<br>

### The adoption process

The following command will tell the AP to announce itself to your UniFi controller;<br>

`set-inform http://ip-of-controller:8080/inform`<br>

Make sure that the AP can communicate with the UniFi controller over port 8080 and that the traffic is not being blocked by a firewall. Maybe needless to say but you have to replace “ip-of-controller” with the IP address of your UniFi controller.<br>
<br>
Now use your browser to login to the UniFi controller and go to “Devices”. You should be able to see that your AP is waiting for adoption. Click that you want to adopt the AP. Go back to your SSH session and once more you have to give the command;<br>

`set-inform http://ip-of-controller:8080/inform`<br>

Go back to your browser and refresh your UniFi controller page, after a while the AP should now be connected and functioning. Once the AP has been adopted by your UniFi controller you can still SSH to the AP but you will have to use the same credentials that you are using to login to the controller.
