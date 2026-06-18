# Add your own feature
Since the [commit](https://github.com/xiaprojects/roastbeef/issues/121) you can easily add your own module or feature.
### Concept on custom features
1. User Interface shall be HTML/JS compatible with existing Angular page management
2. You can leverage existing Browser events
3. You can add your own events using "bridge" events interface
4. Everything shall into one single tgz built from root / (in the future it will become a DEB package)

### Feature access
1. You can access to the feature inside OTA menu
2. You can customise the navigation.json to add your addons path

### Installation
1. Once you build the TGZ (in the future it will become a DEB package)
2. Go on Discord and share it
3. If it pass the sanity check we will upload it into OTA Cloud
4. Users can download it using OTA Screen

## Addons Example
1. [Web Interface Display](https://github.com/xiaprojects/roastbeef/blob/aae7a7785aa0f2f59958d2ad588af1a3e4c756c7/web/RB-01/addons/example.html#L11)
2. [Business logic for Display](https://github.com/xiaprojects/roastbeef/blob/aae7a7785aa0f2f59958d2ad588af1a3e4c756c7/web/RB-01/addons/js/example.js#L114)
3. Use internal Events like example.js or inject your sensor from REST API

### Bridge interface
#### Browser
`function bridgeUpdatedEventListener(event)`
#### Linux Service
`curl -X POST http://localhost/bridge/float -d '{"BridgeExample":10}'`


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