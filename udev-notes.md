added udev rule to make arduino have persistant address every time.

Notes summarized from:
https://www.raspberrypi.org/forums/viewtopic.php?f=44&t=90265


    pi@raspberrypi:~$ sudo udevadm info --query=property --name=/dev/ttyUSB0 | grep SERIAL
ID_SERIAL=Generic_USB_to_Serial_Converter_OCB6NCRD
ID_SERIAL_SHORT=OCB6NCRD
