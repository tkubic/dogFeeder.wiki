added udev rule to make arduino have persistant address every time.

Notes summarized from:
https://www.raspberrypi.org/forums/viewtopic.php?f=44&t=90265

`sudo udevadm info --query=property --name=/dev/ttyUSB0 | grep SERIAL`

will return something like:

`ID_SERIAL=FTDI_FT232R_USB_UART_A4007c4g
ID_SERIAL_SHORT=A4007c4g`

then add a rule:

`sudo nano /etc/udev/rules.d/99-usb-serial.rules`

add the following to the .rules file:

`ACTION=="add",ENV{ID_BUS}=="usb",ENV{ID_SERIAL_SHORT}=="A4007c4g",SYMLINK+="dogFeeder"`


This blog post is also interesting. Discusses a lot more about udev:
http://rolfblijleven.blogspot.nl/2015/02/howto-persistent-device-names-on.html



