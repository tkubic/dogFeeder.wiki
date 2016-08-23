added udev rule to make arduino have persistant address every time.

Notes summarized from:
https://www.raspberrypi.org/forums/viewtopic.php?f=44&t=90265


    sudo udevadm info --query=property --name=/dev/ttyUSB0 | grep SERIAL
    ID_SERIAL=Generic_USB_to_Serial_Converter_OCB6NCRD
    ID_SERIAL_SHORT=OCB6NCRD

will return something like:
    ID_SERIAL=FTDI_FT232R_USB_UART_A4007c4g
    ID_SERIAL_SHORT=A4007c4g

then add a rule:
    sudo nano /etc/udev/rules.d/99-usb-serial.rules

add the following:
    ACTION=="add",ENV{ID_BUS}=="usb",ENV{ID_SERIAL_SHORT}=="A4007c4g",SYMLINK+="dogFeeder"


This blog post is also interesting. Discusses a lot more about udev:
http://rolfblijleven.blogspot.nl/2015/02/howto-persistent-device-names-on.html



