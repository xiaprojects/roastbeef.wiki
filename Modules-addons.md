# Optional features
| Feature | Basic Kit | Standard Kit | Dual Kit  | Notes | Buy Link |
| --- | --- | --- | ---  | --- | --- |
| Audio Out | No | Yes | Yes | | |
| Knob | Yes | Yes | On Primary | | |
| Radio Remote | No | Yes | On Primary | | |
| Autopilot | No | Yes | Both | | |
| Radio Receiver | No | Yes | On Primary | Separate module | |
| Camera | Yes | Yes | Yes | Separate module | |
| Forecast | Yes | Yes | Yes | Requires subscription plan | |
| Internet | Yes | Yes | Yes | Requires subscription plan | |
| EMS | Yes | Yes | Yes, with backup | Separate module | |

# Supported Hardware
| Feature | Hardware | Notes | Buy Link |
| --- | --- | --- | --- |
| Audio Out | RPI 3,4 Jack Stereo | Standard Speaker or you can connect to COMS Radio Audio |  |
| Audio Out | Browser Audio Playback |Android, PC, iPad Browser|  |
| Knob | USB-Keyboard | Wireless Key-Knob |  |
| Keyboard | Browser Keys |Android, PC, iPad Browser|  |
| Backup Battery | to be documented | | |
| Power | to be documented |  |  |
| Radio Remote | USB-RS232 |  |  |
| Radio Remote | RPI GPIO RS232 |  |  |
| EMS Dynon | USB-RS232 | | |
| EMS Garmin | USB-RS232 | | |
| EMS IFD-Net | RS485 | RPI HAT | |
| EMS Rotax 912is | CAN | RPI HAT | |
| Backup Display | RPI HAT| LCD Display |  |
| Camera | USB Camera |  |  |
| Camera | WiFi Camera |  |  |
| Camera | RPI HAT | V4L Compatible |  |
| Redundancy | Ethernet Cable | 2x Parallel systems |  |
# Pictures
## Knob
### Features
* Configurable
* Instant access
* Bring me home (with autopilot)
* Anti turbolence filtering
### Picture
<img src="https://github.com/user-attachments/assets/dda286ad-194d-40cf-887b-c064b15e50ee" width="320" >


# I2C
```
dtparam=i2c_vc=on
```
```
pi@raspberrypi:~ $ i2cdetect -y 0
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:                         -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- -- -- -- -- 2c -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- 53 -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- 68 -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --
pi@raspberrypi:~ $ i2cdetect -y 1
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:                         -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- 77
```