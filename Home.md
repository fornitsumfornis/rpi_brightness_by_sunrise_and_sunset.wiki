Welcome to the rpi_brightness_by_sunrise_and_sunset wiki!

This basic bash script, when placed into your /usr/local/sbin directory and if the proper information is entered into the file (such as location, desired brightness, etc) will sync the local sunrise and sunset times to your 7" raspberry pi display's brightness.  Once placed into the /usr/local/sbin directory, the script will need to be called by adding the following to the last line of your /etc/crontab

     01 2   * * * root /bin/bash /usr/local/sbin/sunrise-sunset.sh  
(Note you may have to adjust the script to delete a different amount of lines depending your /etc/crontab)

Assuming your username is "pi", you will have to make permission modifications in order to get the brightness display to work

     sudo chown root.pi /sys/class/backlight/rpi_backlight/brightness

      sudo chmod 0664 /sys/class/backlight/rpi_backlight/brightness