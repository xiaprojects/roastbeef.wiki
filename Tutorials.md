### How to read this tutorial
This tutorial is easy guide to remember the linux command line to be performed, linux skill are required to operate. Give a look at all chapters: any modification to the FS requires that you make it writeable before.

#### SSL Error Time/Date
Remember that the date time of the RPI shall be aligned otherwise most of the things will not work. Use GPS antenna to automatically set it or issue the following command if you are connetted to internet:
```
sudo systemctl start systemd-timesyncd.service
```


# RB-01 Display setup
Once you have the SD-Card flash with latest RB-01 software you can configure which display are you going to use, this operation is very easy if you do it before plug it into the RPI, otherwise you can do it using ssh on linux terminal.
### Examples of supported displays
You can use any display supported by Linux Rpi: DSI, HDMI, VNC, I2C, SPI.

Example of steps that you shall do on each display:

1. if mandatory set the display resolution in /boot/firmware/cmdline.txt
2. enable the dtparam for the display  in /boot/firmware/config.txt
3. if necessary set the rotation in /home/pi/.config/wayfire.ini

To apply the configuration you can use windows or any sdcard txt editor, be careful!

| Display | cmdline.txt | config.txt | wayfire.ini |
| --- | --- | --- | --- |
| 2.8" Round | video=HDMI-A-1:480x480@60D | [all]<br/>framebuffer_width=480<br/>framebuffer_height=480<br/>hdmi_cvt=480 480 60<br/>hdmi_group=2<br/>hdmi_mode=87 | |
| 6.25" DSI | |  dtoverlay=vc4-kms-dsi-waveshare-panel,6_25_inch | [output:DSI-2]<br/>position = 0,0<br/>transform = 270 |
| HDMI Generic ||||

# RB-01 / RB-03 Tutorial

## Enable writing of Linux conf
/boot/firmware is always read and write, so daily operations are safe, but in the following case you shall unlock the write to filesystem
- Changing Linux files in /etc
- Writing sqlite log in /var/log

### Enable write
```
sudo raspi-config nonint do_overlayfs 1
sudo raspi-config nonint disable_bootro
sudo reboot
```

### Enable read only overlay fs
```
sudo raspi-config nonint do_overlayfs 0
sudo raspi-config nonint disable_bootro
sudo reboot
```

## RB-01 to RB-03
The difference between RB-01 and RB-03 is the Display connected or remote. Examples:
| Scenario | Display | RB |
| --- | --- | --- |
| A | DSI Display connected | RB-01 |
| B | HDMI Display connected | RB-01 |
| C | No display connected| RB-03 |
| D | Remote display| RB-03 |
| E | Remote Tablet| RB-03 |
| F | Remote RB Display | RB-03 |

Q. How do I disable the local display to have performance improvements, ex.: using Raspberry Pi Zero 2W?

A. Disable the display service

1. Enable root write
2. Disable display
```
sudo systemctl disable wayfire
```
3. If you are using a Raspberry that does not support 5Ghz WiFi you shall set the channel
```
nmcli connection modify 'AccessPoint' 802-11-wireless.channel 44
```

## Use all SD card space
Due to distribution all images are shrink, the best aproach is to enlarge the partition. To do that, you can search on internet and use raspi-config tool.
```
sudo raspi-config nonint do_expand_rootfs
```

## Clean Chromium cache
1. Diable overlay
2. Clean cache
```
rm -Rf .config/chromium/
rm -Rf .cache/chromium/
```
3. You can eventually set back the read only fs



## Chromium or distro upgrade
This step may be dangerous, but we need to document it for all the users.
1. Set current date time (reverse date/time):
```
sudo date -s 20260303
sudo date -s 0830
```
2. Connect to the internet
3. Update and upgrade
```
sudo apt update -y
sudo apt upgrade -y
```

## Configuration files
| Topic | Path | Format |
| --- | --- | --- |
| Cloud sync | /boot/firmware/rb/rb-cloud.json | json |
| OIL Probes | /boot/firmware/rb/ems-adc.json | json |
| CHT/EGT Probes | /boot/firmware/rb/ems-chtegt.json | json |
|  | /boot/firmware/rb/ems-chtegt.json | json |

## Change RB WiFi Password
You can easily change the password of the RB using nmtui or command line:
```
sudo nmcli connection modify 'AccessPoint' wifi-sec.psk NEWPASSWORD
```


## Switch between RB-01, RB-03
RB-01 has the display, the RB-03 is without.
### Enable display
```
sudo systemctl enable wayfire.service
```
### Disable display
```
sudo systemctl disable wayfire.service
```

## Internet Connectivity
| Connection | Install | Tutorial |
|---|---|---|
| USB Dongle | Supported out of the box | no modifications |
| USB Thetering | Supported out of the box | no modifications, pay attentions to the power source, it may reduce RPI power and some services will not work properly |
| Ethernet | Supported out of the box | no modifications |
| WiFi Client | Supported out of the box | use nmtui command to setup your WiFi |
| Bluetooth | Supported out of the box | See below |

### Bluetooth Internet Client
1. Set your smartphone as bluetooth hotspot
```
Settings
Internet
Share
Enable Bluetooth
```
2. Pair sytem
```
bluetoothctl
power on
scan on
pair AA:BB:CC:DD:EE:FF
trust AA:BB:CC:DD:EE:FF
```
3. Setup PAN Connection
```
sudo nmcli connection add type bluetooth con-name "BTPAN" autoconnect yes bluetooth.type panu bluetooth.bdaddr "AA:BB:CC:DD:EE:FF"
```
4. Configure switchboard command for RB to bring up the connection
```
sudo nmcli connection up "BTPAN"
```

### Bluetooth Joystick
Steps:
1. Enable pairing on the joystick or remote
2. Pair
```
bluetoothctl
hci0 new_settings: powered connectable bondable ssp br/edr le secure-conn
Agent registered
[CHG] Controller 2C:CF:67:76:4B:D6 Pairable: yes
[ESP32]> power on
Changing power on succeeded
[ESP32]> scan on
SetDiscoveryFilter success
Discovery started
[CHG] Controller 2C:CF:67:76:4B:D6 Discovering: yes
[NEW] Device 99:99:04:04:2F:74 Game-pad
[ESP32]> pair 99:99:04:04:2F:74
Attempting to pair with 99:99:04:04:2F:74
[CHG] Device 99:99:04:04:2F:74 Connected: yes
[CHG] Device 99:99:04:04:2F:74 Bonded: yes
Pairing successful
[CHG] Device 99:99:04:04:2F:74 Modalias: usb:v045Ep0040d0300
[ESP32]> trust 99:99:04:04:2F:74
[CHG] Device 99:99:04:04:2F:74 Trusted: yes
Changing 99:99:04:04:2F:74 trust succeeded
```
3. Joystick automatically reconnect itself

## Internet Pass-through
### Enable to the clients:
/etc/NetworkManager/dnsmasq-shared.d/dnsmasq.conf
```
server=8.8.8.8
listen-address=192.168.10.1
interface=ap0
dhcp-range=ap0,192.168.10.2,192.168.10.200,24h
#dhcp-option=3 <-- without this line
```
### Disable to the clients:
/etc/NetworkManager/dnsmasq-shared.d/dnsmasq.conf
```
server=8.8.8.8
listen-address=192.168.10.1
interface=ap0
dhcp-range=ap0,192.168.10.2,192.168.10.200,24h
dhcp-option=3
```


## Cloud
Cloud app is available here: https://app.rbavionics.com

Steps to enable the cloud:
1. Send an email or write on discord to join the cloud program for FREE
2. You will receive the configuration to be written into the JSON files
3. Enable the service
4. Enable RB Connectivity using ethernet, USB or WiFi

### Enable Cloud Sync
```
sudo systemctl enable rb_cloud_sync.service
```

### Disable Cloud Sync
```
sudo systemctl disable rb_cloud_sync.service
```

# Engine Monitoring System
You can find more details here: https://github.com/xiaprojects/rb-ems-go
## Thermo J,K,L,P
You can use any thermocouple paired, also with wire extension. These are perfect to have CHT/EGT Temperatures.
```
{
    "url": "http://localhost/setEMS",
    "sensors": [
        {
            "name": "cht1",
            "dev": "/dev/spidev1.0",
            "kind": "MAX31856K",
            "gpio": 5,
            "spiMode": 1,
            "r0": 0,
            "r0Offset": 0
        },
        {
            "name": "egt4",
            "dev": "/dev/spidev0.0",
            "kind": "MAX31855",
            "gpio": 23,
            "spiMode": 0,
            "r0": 0.9,
            "r0Offset": 22.0
        }
    ]
}
```



## RPM
RPM is based on GPIO pulse 0->5V, by default is on GPIO 4
```
sudo systemctl enable ems-rpm.service
```


## ADC (OIL Temperature)
The ADC plugin is used to fetch in parallel from VDO instruments the Voltage, there is a formula to adjust your ranges.
An oil temperature sensor on a Rotax 912 is a 1‑wire NTC thermistor sender: as oil temperature rises, the sender’s electrical resistance drops, and the gauge/EFIS converts that resistance into a temperature reading.

First time you shall measure Voltage drop on the instrument to validate the range.

This plugin can be used to map anything ADC 0->5V to any sensor, useful for the following:
- OIL Temperature based on restistor
- OIL Temperature based on powered sensor
- OIL Pressure
- Fuel Pressure
- Fuel Level
- Anything else that has 0->5V

Important: if the voltage in unknown DO NOT USE ADC.

1. Identify your probe with a linear aproximation of Voltage/Level, with the following formula: Volt * r0 + r0Offset
2. Configure the JSON, here is an example:
```
{
  "url": "http://localhost/setEMS",
  "sensors": [
    {
      "name": "oiltemperature",
      "kind": "ADS1115",
      "dev": "1",
      "addr": "0x48",
      "channel": 0,
      "gain_mv": 512,
      "dr_sps": 128,
      "r0": -340,
      "value_type": "int",
      "average_level": 50,
      "r0Offset": 182
    }
  ]
}
```

3. Enable the service
```
sudo systemctl enable ems-adc.service
```

# Manual update
### Compile sources
Important note: due to commercial agreement we cannot push all the sources, it is better to get pre-build images and update packages from OTA or from github.

1. Install go compiler
```
wget https://go.dev/dl/go1.26.1.linux-arm64.tar.gz
tar -zxf go1.26.1.linux-arm64.tar.gz
sudo ln -s /home/pi/go/bin/go /usr/local/bin/go

```
2. Clone repository
```
git clone https://github.com/xiaprojects/roastbeef.git --recurse-submodules -j8 stratux
```
3. Compile it
```
cd stratux
make
```
4. Verify to backup your setup before make install
5. Manual copy the executable
```
sudo systemctl stop stratux
sudo cp stratuxrun /opt/stratux/bin
sudo systemctl start stratux
```
5. Manual copy the interface without overwrite your settings
```
cd web
tar -cz RB-01 |tar -xC /opt/stratux/www/
```
6. You shall manually check if there are new updates on your old configuration into /opt/stratux/web/settings





# Voice Recognition Assistant
Here you can find some examples that are valid at the time of this tutorial, you may dig or change something to reflect actual art status or language.
## Important notes
1. Voice Assistant will work well if your setup is good, otherwise it will not work
2. Test it at your home before installing in the aircraft
3. Check all loop-ground to avoid umbeliveable noises
4. You shall have a good Headphones and good wiring cables
5. You shall know what phrases and sentences you can ask to the system
6. Best is to have dedicated lines for cabin voices
7. We strongly recommend to keep SDCARD readonly and add /var/log into the USB Storage

## Common

## Francois
### Install languages
```
make vosk-model VOICELANG=small-fr
make piper-model PIPER_VOICE=fr/fr_FR/mls/medium/fr_FR-mls-medium
```
### Enable language
Edit the /opt/rbvoice/bin/rbvoice.sh file and uncomment the following lines:
```
VOSKMODEL=$(dirname $0)/../vosk-models/vosk-model-fr-0.22
PIPERONNX=$(dirname $0)/../piper-models/fr_FR-mls-medium.onnx
PIPERCONF=$(dirname $0)/../piper-models/fr_FR-mls-medium.onnx.json
CASESPATH=/boot/firmware/rb/rbvoice-cases.fr.json
```
### Commands
Using a JSON Editor you can play with this: /boot/firmware/rb/rbvoice-cases.fr.json

## Cockpit Voice Recorder (CVR)
The "blackbox" or Orange Box can be found in /var/log/playback
```
without USB storage --> /opt/stratux/www/playback
with USB storage --> /var/log/playback
```
