# Setting static USB names using udev

added udev rule to make arduino have persistant address every time.

Notes summarized from:
https://www.raspberrypi.org/forums/viewtopic.php?f=44&t=90265

to discover what usb devices you have you can type `lsusb` into a terminal to return something like this:

```
Bus 001 Device 005: ID 0cf3:9271 Atheros Communications, Inc. AR9271 802.11n
Bus 001 Device 006: ID 0403:6001 Future Technology Devices International, Ltd FT232 USB-Serial (UART) IC
Bus 001 Device 003: ID 0424:ec00 Standard Microsystems Corp. SMSC9512/9514 Fast Ethernet Adapter
Bus 001 Device 002: ID 0424:9514 Standard Microsystems Corp.
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```

From here the FT232 device (my arduino nano) is attached as **Device 006**. Next we can type in `dmesg | grep usb` to return something like the following:
```
[  764.496438] usb 1-1.3: new full-speed USB device number 6 using dwc_otg
[  764.622999] usb 1-1.3: New USB device found, idVendor=0403, idProduct=6001
[  764.623030] usb 1-1.3: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[  764.623077] usb 1-1.3: Product: FT232R USB UART
[  764.623093] usb 1-1.3: Manufacturer: FTDI
[  764.623108] usb 1-1.3: SerialNumber: A4007c4g
[  765.706805] usbcore: registered new interface driver usbserial
[  765.707050] usbcore: registered new interface driver usbserial_generic
[  765.707290] usbserial: USB Serial support registered for generic
[  765.720736] usbcore: registered new interface driver ftdi_sio
[  765.720963] usbserial: USB Serial support registered for FTDI USB Serial Device
[  765.721975] usb 1-1.3: Detected FT232RL
[  765.723270] usb 1-1.3: FTDI USB Serial Device converter now attached to ttyUSB0
```

this tells us that the FTDI device was attached as **ttyUSB0**. So now we can type in the following:
```
sudo udevadm info --query=property --name=/dev/ttyUSB0 | grep SERIAL
```

which will return something like:
```
ID_SERIAL=FTDI_FT232R_USB_UART_A4007c4g
ID_SERIAL_SHORT=A4007c4g
```

then add a rule to `sudo nano /etc/udev/rules.d/99-usb-serial.rules`

add the following to the .rules file, you can replace "dogFeeder" with whatever you want:

`ACTION=="add",ENV{ID_BUS}=="usb",ENV{ID_SERIAL_SHORT}=="A4007c4g",SYMLINK+="dogFeeder"`

you may have to reload the rules with `sudo udevadm control --reload-rules`, and/or `sudo udevadm trigger`

to check and see if it worked enter `ls -l /dev/ttyUSB0` to get something like

`crw-rw---- 1 root dialout 188, 0 Sep  2 01:03 /dev/ttyUSB0`

these results should look similar to when you enter `ls -l /dev/dogFeeder`

`lrwxrwxrwx 1 root root 7 Sep  2 01:03 /dev/dogFeeder -> ttyUSB0`



This blog post is also interesting. Discusses a lot more about udev:
http://rolfblijleven.blogspot.nl/2015/02/howto-persistent-device-names-on.html



