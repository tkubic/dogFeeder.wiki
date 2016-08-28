Wanted to dogFeeder.py script to run at reboot automatically so I added it to crontab as below:

`crontab -e`

at the bottom add:

`@reboot /usr/bin/python /home/pi/dogFeeder/dogFeeder.py >> /home/pi/dogFeeder.log 2>&1`

the `>> /home/pi/dogFeeder.log 2>&1` part was only for debugging and isn't necessary. 