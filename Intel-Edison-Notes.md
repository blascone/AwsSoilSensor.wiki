This is a collection of notes of all the problems I encountered and of my considerations regarding Intel Edison board.

### Flashing your edison board

First thing to do is flash your board.
Follow this guide https://software.intel.com/en-us/flashing-firmware-on-your-intel-edison-board-linux
One thing that they don't tell you: CONNECT BOTH EDISON'S USB PORTS TO YOUR PC !!

### configuring wifi
Before running the command *configure_edison --wifi*, disable the usb connection with the command *ifconfig usb0 down*


### Installing NVM
before installing NVM:
```
opkg update
opkg install tar
```
Install node 6.*.* that is compatible with cylon js modules



### Installing on Intel 32bit Yocto based opkg image

```
echo "src mraa-upm http://iotdk.intel.com/repos/3.5/intelgalactic/opkg/i586" > /etc/opkg/mraa-upm.conf
opkg update
opkg install mraa
```