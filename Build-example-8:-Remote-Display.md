## Remote Stratux display
The RB-05 or RB-07 is a remote display for RB-01 or RB-03 which can be connected in the following ways:
| Type | Connection | Notes | Known issues |
| --- | --- | --- | --- |
| Wired | USB | Install into the RB-05 or RB-07 the dedicated USB wired version and configure following the tutorial below | if USB power source of RB-01/03 is not stable it add some glitches on the communication and can create issues on the Attitude |
| Wired | UART TTL | Wire the RB-05/07 to RB-01/03 using the GPIO available TTL serials | Do not set more than 115200, verify your Raspberry Pi that correctly support multiple UART/TTL to manage Bluetooth/Serial/GPS |
| Wireless | WiFi | Beta build available using GDL90 protocol | CPU and power consuming we discourage this aproach |
| Wireless | Bluetooth BLE| Supported out of the box | On Raspberry Zero 2W you can find some disconnections based on the RPI Chip, you can use external USB-BT adaptor or enable watchdog script |
### USB Wired RB-05 to RB-01
This tutorial cover the RB-05/07 to RB-01/03. First of all you need to be user USB power source to your RPI is stable and enables all the USB ports powered, otherwise attitude and data will not be realiable. Use high quality USB data cable.


Into /etc/rc.local create the symbolic link to enable the ESP32S3 Display to be writeable as NMEA-FLARM sentences from stratux:
```
# Enable USB->RS232 to FLARM or RB-05/RB-07
ln -s /dev/ttyACM0 /dev/serialout_nmea0
```

Inside /boot/firmware/stratux.conf add/check the following settings:
```
  "SerialOutputs": {
    "/dev/serialout_nmea0": {
      "DeviceString": "/dev/serialout_nmea0",
      "Baud": 115200,
      "Capability": 8
    }
  }
```