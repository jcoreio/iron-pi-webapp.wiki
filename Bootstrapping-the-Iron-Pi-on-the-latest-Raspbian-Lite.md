These instructions will guide you through the process of flashing the latest stock Raspbian Lite to an Iron Pi, and then installing the Iron Pi software.

### Flash the Iron Pi

Instructions for programming the Iron Pi (referred to as the "target" here) from any other Raspberry Pi compatible device (referred to as the "host" here):

- Follow the [Raspberry Pi Foundation's instructions to install the 'rpiboot' utility](https://www.raspberrypi.org/documentation/hardware/computemodule/cm-emmc-flashing.md)
- Download the latest **Raspbian Lite** distribution from the [Raspberry Pi release download page](https://www.raspberrypi.org/downloads/raspbian/) 
- With the Iron Pi's power off, connect the Iron Pi's "CPU" Micro USB port to a USB-A port on the Raspberry Pi host
- Power up the Iron Pi
- Check the list of disks before mounting the Iron Pi's flash: 
  - `ls /dev | grep sd`
- Use the `rpiboot` utility to access the target Iron Pi's flash from the host device:
  - `cd rpiboot`
  - `sudo ./rpiboot`
- Check the list of disks after mounting the Iron Pi's flash, and see what's been added:
  - `ls /dev | grep sd`. The new added entry should be something like `/dev/sda` or `/dev/sdb`, depending on how many USB compatible drives were already attached.
- Flash the image:
  - `sudo dd if=<PATH TO DOWNLOADED RASPBIAN LITE IMAGE> of=/dev/sd<DRIVE_LETTER> bs=4MiB`
  - Example: `sudo dd if=~/2017-11-29-raspbian-stretch-lite.img of=/dev/sda bs=4MiB`

### Enable SSH and log in

- Unplug and re-plug the USB cable between the Iron Pi and the host device, which should cause the flashed volumes to mount at `/media/pi` on the host device
- Create a file on the target `/boot` volume that enables SSH:
  - `touch /media/pi/boot/ssh`
- Disconnect the USB cable from the Iron Pi's 'CPU' port, and power cycle the Iron Pi
  - **CAUTION:** the Iron Pi will now be accessible via SSH with default OS username `pi` and password `raspberry`. Make sure you complete the setup process to secure the device before connecting it to a production network.
- Install `nmap` to help locate the Iron Pi:
  - On Raspbian / Ubuntu: `sudo apt-get install nmap`
  - Other platforms: see [nmap.org](https://nmap.org/) for instructions
- Locate the Iron Pi:
  - `sudo nmap -p 22 --open <ADDRESS_RANGE>`
  - For example, if your network has a `192.168.1.*` address range, you can find the Iron Pi with `sudo nmap -p 22 --open 192.168.1.*`
- Log into the Iron Pi:
  - `ssh -l pi <ADDRESS_OF_IRON_PI>`, username `pi`, password `raspberry`