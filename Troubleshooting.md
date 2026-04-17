## WiFi
### 2.4Ghz vs 5Ghz
* Number of supported WiFi client: 3
We strongly suggest to have WiFi 5Ghz with 20MBit Bandwidth, but as you know this is supported only on Raspberry 5.
#### Set 2.4Ghz WiFi on RB-01 with Raspberry Zero or 3
You shall connect to the device using USB-Ethernet or Ethernet, once you are set with ssh here are steps:
1. Make file system writeable
2. sudo nmcli connection modify 'AccessPoint' 802-11-wireless.band b 802-11-wireless.channel 1

## Bluetooth
* Number of supported Bluetooth client: 2

### Bluetooth hci0: Opcode 0x2006 tx timeout
This behaviour is happening in Raspberry Zero 2W after 1h20m of uptime with traffics, we strongly suggest to make the following alternatives before going with with watch dog workaround:
#### Suggested BT alternatives
1. Use 10€ USB BT dongle BLE 4 or 5.0 and disable internal BT
2. Wire the remote device using mini UART
3. Wire the remote device using USB UART
4. Wire the remote device using USB Console


#### Watchdog workaround
1. Make the filesystem writeable
2. Create the following script: /home/pi/hci0-watchdog.sh
3. chmod a+x /home/pi/hci0-watchdog.sh
4. append this script into /etc/rc.local before exit 0
```
/home/pi/hci0-watchdog.sh &
```


#### hci0-watchdog.sh
```
#!/usr/bin/env bash
set -euo pipefail

PATTERN='hci0: Opcode 0x2006 tx timeout'

journalctl -k -f -o cat | while IFS= read -r line; do
    case "$line" in
        *"$PATTERN"*)
            logger -t tx-timeout-watchdog "Matched kernel log: $line"
            /usr/bin/sudo /sbin/reboot
            exit 0
            ;;
    esac
done
```