Raspberry Pi Plex mediaserver build


Prepare an SD card with Raspbian Light, and allow ssh access.

    ssh pi@raspberrypi.local

Configure the Raspberry Pi to your liking

    sudo nano raspi-config

Don't forget to expand the file system. This will give the system enough memory to stream video files properly.

Update the OS

    sudo apt-get update
    sudo apt-get upgrade  

Source: [https://snapcraft.io/install/plexmediaserver/raspbian](https://snapcraft.io/install/plexmediaserver/raspbian)

    sudo apt-get install snapd

Reboot the system

    sudo reboot

Install snap core

    sudo snap install core

Install Plex Media Server

    sudo snap install plexmediaserver

Connect the usb (HDD or SSD) drive and reboot

    sudo reboot

Create the share directory:

    sudo mkdir /mnt/usb

Check and note the UUID of the drive:

    sudo blkid

Create the mount at boot:

    sudo nano /etc/fstab

Enter the following at the end of the file:

    UUID=xxxxxxxx /mnt/usb ext4 defaults 0

Source: [https://pimylifeup.com/raspberry-pi-afp/](https://pimylifeup.com/raspberry-pi-afp/)

Create an AppleTalk share:

    sudo apt-get install netatalk

Stop the service:

    sudo /etc/init.d/netatalk stop

Open the configuration file:

    sudo nano /etc/netatalk/afp.conf

Edit the mount folder:

    [Global]
    guest account = pi

    [Media]
    path = mnt/usb/Media

This assumes you have created a /Media folder on the drive. Otherwise, change the path appropriately

Source: [https://superuser.com/questions/1472177/cant-use-usb-external-hard-drive-connected-to-raspberry-pi-4-for-time-machine-o](https://superuser.com/questions/1472177/cant-use-usb-external-hard-drive-connected-to-raspberry-pi-4-for-time-machine-o)

Change the permissions of the shared drive:

    sudo chmod -R 777 /mnt/usb

Start the service again

    sudo /etc/init.d/netatalk start

Reboot:

    sudo reboot

Access the server and configure appropriately:

    raspberrypi.local:32400/web/

You can access and populate the shared drive from your Mac through the Finder. In the Menu Select "Go", then "Connect to server..."

    afp://raspberrypi.local

You may need to provide the login (Pi) and Password for the Raspberry Pi server.


