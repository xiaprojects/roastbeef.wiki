In this tutorial we are going to cover all the steps to validate and use different GPS from out-of-the-box supported.
## Stratux 1.6 EU
This table is only working on OLD 1.6 EU, it is not valid anymore on the RB new device. This tutorial requries the linux skill and knowledge on how to make changes permanent. If you do not have the skill go on the second table
### Auto baud with ublox protocol
| Step | Description | Command | Expected output |
| --- | --- | --- | --- |
| 1 | Verify Stratux EU Version to be 1.6 | Open the browser on http://192.168.10.1 and check in the title if it meet| 1.6 EU
| 2 | Verify if UART is already enabled | `cat /boot/firmware/config.txt` | enable_uart=1 |
| 3 | Verify if the linux kernel is enabling the device in 1.6 EU |  `ls /dev/serial0` | File exist |
| 4 | Make a symbolic link to allow stratux use it | `sudo ln -s  /dev/serial0 /dev/ublox7` | Link created |
| 5 | Make dure the GPS is up and running | `cat  /dev/ublox7` | Valid NMEA are printed |
### Manual baud
| Step | Description | Command | Expected output |
| --- | --- | --- | --- |
| 1 | Verify Stratux EU Version to be 1.6 | Open the browser on http://192.168.10.1 and check in the title if it meet| 1.6 EU
| 2 | Verify if UART is already enabled | `cat /boot/firmware/config.txt` | enable_uart=1 |
| 3 | Verify if the linux kernel is enabling the device in 1.6 EU |  `ls /dev/serial0` | File exist |
| 4 | Make dure the GPS is up and running | `cat  /dev/serial0` | Valid NMEA are printed |
| 5 | Enable manual baud rate | `cat /boot/firmware/stratux.conf` | See the code below: |
```
"GpsManualConfig": true,
"GpsManualDevice": "/dev/serial0",
"GpsManualChip": "ublox",
"GpsManualTargetBaud": 9600
```
### Notes
* VK-162 is automatically creating the devices /dev/ublox7 --> /dev/ttyACM0

## RB
The RB distribution supports only the original tested GPS, for changed join discord channel and make the support subscription
### Auto baud with ublox protocol
The RB-01 or RB-03 distribution force the symlink every reboot in /etc/rc.local
Example of /etc/rc.local
```
ln -s /dev/ttyAMA0 /dev/ublox8
ln -s /dev/ttyAMA1 /dev/radio0
ln -s /dev/ttyAMA2 /dev/serialout_nmea0
ln -s /dev/ttyAMA3 /dev/serialout_nmea1
```
The best aproach shall be to set UDEV USB-Major-Minor to directly mount the device, due to KIT and make it easier to buiders we choose to ship the image with this configuration based on this symlink.

Notes the GPS detector is based on name of the device so if you are aware set it as ublox7-8-9 to maximise the performance