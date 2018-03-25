If you plan to run a database on your Pi it may be a wise idea to use a different and more trust worthy data carrier then a SD card. SD Cards have a limited read/write cycle, with a USB Flash drive you will enjoy performance boosts, speed and reliability improvements.

I've used a Sandisk Data Traveler, 32Gb.

### What you need

* The latest version of [Raspbian](https://www.raspberrypi.org/downloads/raspbian/), by the time of this blog post it was Stretch. I took the "Lite" edition.
* A SD Card.
* A quality USB Flash Drive, like from Sandisk or Kingston.

### Load your SD card and USB Flash drive

Open a terminal window and type the following command if you’re using MacOS (inc OS X):
```
diskutil list
```
Or if you’re using a Linux machine (ie Ubuntu):
```
fdisk -l
```
You should see something similar to this (if you’re using OSX):
```
/dev/disk5 (external, physical):
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:     FDisk_partition_scheme                        *7.9 GB     disk5
   1:             Windows_FAT_32 boot                    43.8 MB    disk5s1
   2:                      Linux                         7.8 GB     disk5s2
```
You can see that the MicroSD card is located at /dev/disk5. This might vary on your machine. The next step is to unmount the SD card using the following command in MacOS (inc OS X):
```
diskutil unmountDisk /dev/disk5
```
In case you’re using Linux (ie Ubuntu), unmount your MicroSD card with:
```
sudo umount /dev/sdb5
```
Make sure the Raspbian image is unzipped.
Next write the image to the device using:
```
sudo dd bs=1m if=2018-03-13-raspbian-stretch-lite.img of=/dev/disk5
```
After a while, the files will finish copying from the Raspbian Stretch image to the MicroSD card.
Once this is done, eject the SD card in OSX:
```
diskutil unmountDisk /dev/disk5
```
Or if you’re in Ubuntu or any other Linux distro:
```
sudo umount /dev/sdb5
```
Repeat these steps but now for the USB Flash Drive.
In case you want to start your Pi headless and SSH running, add a file with the name "ssh" to the SD card and USB Flash drive;
```
touch ssh
```

### Prepare your Pi
You need to insert the SD card into the Raspberry Pi and boot it up. Once you’re booted and logged in, make sure you’re up-to-date using:
```
sudo apt-get update -y && sudo apt-get upgrade -y
```
Now you need to modify the config file to try and get the device to boot from the USB Flash devices.
Next, edit the config file using this command:
```
sudo vi /boot/config.txt
```
Add the following line to the bottom of the file:
```
program_usb_boot_mode=1
```
Write the changes to the file with **[ESC]:wq**
### Boot Raspbian from USB Flash drive
Now you need to insert the prepared USB flash drive into the Raspberry Pi. From the Raspberry Pi terminal, restart using:
```
sudo reboot
```
Once rebooted, from the terminal in the Raspberry Pi, type the following command:
```
vcgencmd otp_dump | grep 17
```
If you see 17:30200000a, the OTP has been successfully reconfigured. Shut down your Raspberry Pi:
```
sudo halt
```
Once the Raspberry Pi is completely shut down, remove the MicroSD leaving only the USB Flash drive. Reconnect the power and the Raspberry Pi will restart from the USB Flash drive.

### Not a command-line hero?
If you are not feeling comfortable writing images on the command-line, there is a good alternative.
Check out [Apple-Pi Baker](https://www.tweaking4all.com/downloads/raspberrypi/ApplePi-Baker.zip)
