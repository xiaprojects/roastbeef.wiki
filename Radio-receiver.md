### Introduction
Thanks to the team of [rtl_airband](https://github.com/charlie-foxtrot/RTLSDR-Airband) it is possible to use a free RTL SDR receiver to listen up to 4x AM Airband frequencies.
### Example of playback
![RoastBeed - Remote Radio Controller](https://github.com/user-attachments/assets/7497e153-81e1-45a0-8432-8db3bf4b49e3)

# Requirements
* Free RTL SDR
* Antenna for airband 130Mhz
* rtl_airband
* Speaker (or Radio IN) connected to the Raspberry Stereo Output Jack 3.5mm

# Setup
The rtl_airband configure and receive the Airband voice frequencies and playback using Pulse audio. Also it is used to write a MP3 file into a web shared folder where the Stratux Browser Client can re-playback it.
## Compilation
https://github.com/charlie-foxtrot/RTLSDR-Airband/wiki/Installation
## Configuration
### rtl_airband.conf
```devices:
({
  type = "rtlsdr";
  index = 1;
  gain = 42;
  correction = 130;
  afc = 0;
  tau = 600;
  mode = "scan";
  channels:
  (
    {
      freqs = ( 130.000, 125.600, 126.905, 125.750, 121.5 );
      labels = ( "130M", "LIRZ", "LIQB", "ROME", "EMER" );
      outputs: (
        {
          type = "pulse";
        },
        {
          type = "file";
          directory = "/home/pi/stratux/web/playback/";
          filename_template = "radio";
split_on_transmission = true;
include_freq = true;
        },
        {
          type = "icecast";
          server = "127.0.0.1";
          port = 8080;
          mountpoint = "stream.mp3";
          name = "Pilots";
          genre = "ATC";
          description = "My local airport - aggregated feed";
          username = "source";
          password = "stefano";
          send_scan_freq_tags = true;
        }
      );
    }
  );
 }
);```