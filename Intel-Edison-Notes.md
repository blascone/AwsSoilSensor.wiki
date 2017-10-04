# INTEL EDISON NOTES

### Flashing your edison board

First thing to do is flash your board.
Follow this guide https://software.intel.com/en-us/flashing-firmware-on-your-intel-edison-board-linux
One thing that they don't tell you: CONNECT BOTH EDISON'S USB PORTS TO YOUR PC !!

### configuring wifi
Before running the command *configure_edison --wifi*, disable the usb connection with the command *ifconfig usb0 down*
