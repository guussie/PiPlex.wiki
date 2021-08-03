Raspberry Pi Plex mediaserver build


Prepare an SD card with Raspbian Light, and allow ssh access.

    ssh pi@raspberrypi.local

Configure the Raspberry Pi to your liking

    sudo nano rasps-config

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

