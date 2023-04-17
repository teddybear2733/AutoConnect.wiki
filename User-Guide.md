## Turnkey Setup (Preferred Method)

Current Version:
1. Go to -> [Base Images](https://github.com/teddybear2733/AutoConnect/blob/main/Base%20Images/) and download the corresponding Raspberry Pi image for your hardware.
1. Select the .wic.bz2 file downloaded in step 1 and write to your SD card.
1. Run ```umount ~/media/<username>/<sdcard_name>```
1. Run ```sudo apt-get install bmap-tools bunzip2```
1. Run ```bunzip2 -f <name of bz2 file>```
1. Run ```sudo bmaptool create -o RPI.bmap <name of wic file>```
1. Run ```lsblk``` and see where your sd card is mounted and remember it. Should be /dev/sd*
1. Run ```sudo bmaptool copy --bmap RPI.bmap <name of wic file> </dev/ from step above>```
1. Wait for it to finish then simply boot up the raspberry pi

Future Version
1. Go to -> [Base Images](https://github.com/teddybear2733/AutoConnect/blob/main/Base%20Images/) and download the corresponding Raspberry Pi image for your hardware.
1. Visit the [Raspberry Pi](https://www.raspberrypi.com/software/) website and download the Raspberry Pi Imager
1. Select the .img file downloaded in step 1 and write to your SD card.
1. Insert the SD card into your Raspberry Pi and power on the board.
1. You will see the AutoConnect logo on boot if the imaged was installed correctly.
1. The OS will first run change some configurations and reboot, this is normal.
1. After the reboot you the UI Overlay should launch on startup and all the apps should be functioning.

## OS Navigation

### Here is what the OS should look like
![UI](https://github.com/teddybear2733/AutoConnect/blob/main/Artifacts/Screenshot%202023-03-27%20at%202.00.15%20AM.png)

### The Default Applications are as follows

* TunerStudioMS
* Android Auto
* MegaLogViewer
* Files
* Terminal
* Settings

To access an app simply select on the icon and wait for the app to load. When you would like to quit the app, simply press the X in the top right corner and then press the "Return to Home" button at the bottom of the screen to return to the main menu.

## Building the OS (Advanced Users)

If you plan on replacing the existing applications with different ones or you would like to compile the OS for another platform, follow these steps.

Pre-requisites
* You will need at least 80gb of free space on your machine
* Tested working with Ubuntu 18.04, newer versions might not work
* Issues with using an OS that has G-libc newer than 2.29
* Recommended to be built on debian 10 based OS's
* Requires root privledges to be able to run

Setup
1. Clone the repository with the following command.
* ```bash git clone --recurisve git@github.com:teddybear2733/AutoConnect.git```
1. In Navigate to the Code folder and run the following command.
* ```bash ./setup_environment.sh```
1. This will install all necessary APT packages and set the submodules to the correct branches

Add Additional Applications
1. Navigate to Code/AutoConnetApp/Applications and you will see the default apps. Add any new applications to this folder that you would like to.

Building for other devices (For users with Yocto Knowledge)
1.



