### Scenario
The RB-06 is Android based RB-Avionics device. You can spawn Android VM and Android Apps in many ways, as example in this case we are talking about Waydroid helper which enables Linux based RB-01 to "upgrade" to RB-06.
**One single device to have all avionics features**
### Problem
Android Navigation and Helper apps requires to have GPS, the existing waydroid rom does not ship with the libraries or components to integrate NMEA serial GPS to the Android HAL Location GNSS
### Solution
Use existing Lineage GPS NMEA injected modules to pass the location to Android subsystem
### Requirements
| Requirement | Where to find it |
| --- | --- |
| RB-01 | Use the [Releases](https://github.com/xiaprojects/roastbeef/releases) link to install a clean SDCard |
| RB-06 Upgrade | Install any Android VM, example is Waydroid |
| Lineage Android 16 Image with GNSS | Search on google Raspberry Pi 5 Android 16 lineage-23.2-20260128-UNOFFICIAL-KonstaKANG-rpi5.img |
| Waydroid Android 16 System Image |[lineage-23.2-20260313-GAPPS-waydroid_arm64-system.zip](https://sourceforge.net/projects/waydroid-atv/files/images/system/waydroid_arm64/lineage-23.2-20260313-GAPPS-waydroid_arm64-system.zip/download)|
| Waydroid Android 16 Vendor Image |[lineage-23.2-20260313-MAINLINE-waydroid_arm64-vendor.zip](https://sourceforge.net/projects/waydroid-atv/files/images/vendor/waydroid_arm64/lineage-23.2-20260313-MAINLINE-waydroid_arm64-vendor.zip/download)|
| All Hardware | Amazon |
## Steps
### Inside Host Linux
1. You must be sure there is a /dev/DEVICE which is chmod 666 having a searial NMEA
2. Propagate the /dev/DEVICE into Android VM as /dev/ttyACM0:
```
Into /var/lib/waydroid/lxc/waydroid/config_nodes
add the line:
lxc.mount.entry = /dev/ttyACM0 dev/ttyACM0 none bind,create=file,optional,mode=644,ptmxmode=666 0 0
```

### Inside System.img
1. None

### Inside Vendor.img
1. Resize the Vendor.img to enable you to copy the files
2. Mount original raspberry pi 5 Android 16 Lineage image which is multi partition
3. Copy the file preserving all the permissions:
```
cd /media/lineageVendor
tar -c ./lib64/android.hardware.gnss@1.0.so ./lib64/hw/android.hardware.gnss@1.0-impl.so \
./etc/init/android.hardware.gnss@1.0-service.rc ./bin/hw/android.hardware.gnss@1.0-service \
./lib64/hw/gps.default.so ./etc/permissions/android.hardware.location.gps.xml | tar -xC /media/target
```
4. Add into build.prop the following lines (Important note, there are different .so implementation and if you do not know which one you are going to add you shall add also the reduntant lines)
```
persist.vendor.gps.device=ttyACM0
persist.vendor.gps.ttybaud=115200
persist.vendor.gps.time_sync=60
ro.kernel.android.gps=ttyACM0
ro.kernel.android.gps.speed=115200
ro.factory.hasGPS=true
```
5. Add to etc/vintf/manifest.xml the following:
```
<hal format="hidl">
    <name>android.hardware.gnss</name>
    <transport>hwbinder</transport>
    <version>1.0</version>
    <interface>
        <name>IGnss</name>
        <instance>default</instance>
    </interface>
</hal>
```

### Usefull commands
#### Resize vendor.img
Verify loop2
```
dd if=/dev/zero of=/etc/waydroid-extra/images/vendor.img bs=1M count=10 oflag=append conv=notrunc
losetup --show -f /etc/waydroid-extra/images/vendor.img
e2fsck -f /dev/loop2
resize2fs /dev/loop2
losetup -d /dev/loop2
mount /etc/waydroid-extra/images/vendor.img /media/target
```
#### Mount Lineage source image
Verify loop1p6
```
losetup -P -f lineage-23.2-20260128-UNOFFICIAL-KonstaKANG-rpi5.img
mkdir /media/lineageVendor
mount /dev/loop1p6 /media/lineageVendor
```

#### Waydroid startup script
```
#!/bin/bash
export WAYLAND_DISPLAY=wayland-1
export XDG_SESSION_CLASS=user
export XDG_SESSION_ID=1
export XDG_RUNTIME_DIR=/run/user/1000
sudo chmod 666 /dev/ttyACM0

exec waydroid show-full-ui
```

## FAQ
| Question | Answer |
| --- | --- |
| Can I use Raspberry Pi 5 2GB? | No, it will not work |
| Which GPS hardware are supporrted? | All NMEA |
| Can I use the stratux serial_nmea_output device? | Yes |
| Is it working also in multiple RB-Avionics devices GPS is installed in another box and it is accessible via TCP/IP? | Yes, use the nc command

