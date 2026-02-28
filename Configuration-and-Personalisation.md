# Features
### Things that you can configure
| Section | Topic | Range | How to |
| --- | --- | --- | --- |
| Database | Map 2D | USA-Europe | See below, any mbtiles is compatible |
| Database | Map 3D | USA-Europe | Check on Discord |
| Database | Airfields | USA-Europe | Check on Discord |
| Database | Radio Zones | USA-Europe | Check on Discord |
| Synthetic | My Aircraft| GLB Files| Check on Discord |
| Radio | Add SDR Reiver| Listen the radio and playback | Check on Discord |
| Radio | Remote commands| KRT2/Garmin/Trig| Check on Discord |
| Autopilot| Autopilot| Send remote commands| Check on Discord |
| Autopilot| Autopilot| Backup sender| Check on Discord |
| Autopilot| Autopilot| Import Skydemon or EasyVFR route| Check on Discord |
| Display | Supported size | ANY | Check on Discord |
| User Interface | Drop or Add screens| Send remote commands| Check on Discord |
| EMS| Probes | ADC, Pulse, Thermocouples, P100 | Check on Discord |
| Attitude | Magnetometer| Magnetometer| Check on Discord |
| Attitude| Pitot| Pitot| Check on Discord |
| Integrations | Vertical Power |  Display Power usage and turn on/off devices| Check on Discord |
| Integrations | RB-05 Integration |  Display traffic | Check on Discord |
| Integrations | RB-07 Integration |  Display traffic | Check on Discord |
| Integrations | Voice Commands|  Interact with natural language | Check on Discord |
| Integrations | Switch Trigger|  Using internal commands or GPIO | Check on Discord |



## Install 2D Maps
This tutorial is updated from original stratux, it requires write access of the sdcard, to do that search for tutorials.
```
cd /opt/stratux/mapdata
cat download_mapdata.sh |grep wget |bash
```