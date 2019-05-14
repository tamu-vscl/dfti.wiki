# Board Image
Flash the console/IoT image available from [here](http://beagleboard.org/latest-images). Flash it to the eMMC on the BeagleBone (>= Rev C).

# Board Setup
## Update Software
Use `sudo -i` to become `root`.
```
# apt update
# apt upgrade
```
## Debloat
```
# apt purge bone101 c9-core-installer nodejs
```

## Setup UARTs.
### Configure `/boot/uEnv.txt`

Make the `uEnv.txt` look something like this:
```bash
#Docs: http://elinux.org/Beagleboard:U-boot_partitioning_layout_2.0

uname_r=4.4.54-ti-r93

# U-Boot Overlays
#    Documentation: http://elinux.org/Beagleboard:BeagleBoneBlack_Debian#U-Boot_Overlays

# Master Enable
enable_uboot_overlays=1
# Disable auto loading of virtual capes (emmc/video/wireless)
disable_uboot_overlay_video=1
# Cape Universal Enable
enable_uboot_cape_universal=1

# U-Boot Overlays
cmdline=coherent_pool=1M net.ifnames=0 quiet cape_universal=enable

#In the event of edid real failures, uncomment this next line:
#cmdline=coherent_pool=1M net.ifnames=0 quiet cape_universal=enable video=HDMI-A-1:1024x768@60e

# Enable cape-universalh.
cape_enable=bone_capemgr.enable_partno=cape-universalh

uuid=ef7d5e33-79e1-4025-95b6-c0eb214b2924
```

You should probably make a backup of the original file first:
```
# cp /boot/uEnv.txt /boot/uEnv.txt.bak
```

### Configure Pins
Modern BeagleBones use the `config-pin` application. Using the [BBIOConfig](https://github.com/machinekoder/BBIOConfig) GUI, select the `cape-universalh` overlay, and set the following pins to UART:
* `P9_11`: `UART4_RXD`
* `P9_13`: `UART4_TXD`
* `P9_21`: `UART2_TXD`
* `P9_22`: `UART2_RXD`
* `P9_24`: `UART1_TXD`
* `P9_26`: `UART1_RXD`
* `P8_37`: `UART5_TXD`
* `P8_38`: `UART5_RXD`

Save the configuration as a `.bbio` file, e.g. `dfti_uart_config.bbio`, and copy it to the BeagleBone Black. As root, run
```
# config-pin -f <filename>.bbio
```
I had problems with the `overlay` option, so I trimmed the file down to 
```
# File generated with BB pin configurator
# title: BeagleBone Universal IO Configurator
# overlay cape-universalh
P8_37 uart
P8_38 uart
P9_11 uart
P9_13 uart
P9_21 uart
P9_22 uart
P9_24 uart
P9_26 uart
```

## DFTI Dependencies
### Install Qt5
```
# apt install libqt5network5 libqt5serialport5
```
This will install the Qt5 network and serial port functionality and the core Qt5 libraries.

### Install ExFAT Support
This will allow using `exfat` formatted Micro SD cards:
```
# apt install exfat-fuse
```

## Real Time Clock
It is recommended to install an RTC so that the BeagleBone keeps time between reboots. For this we need the `i2c-tools` and `ntpdate` packages:
```
# apt install i2c-tools ntpdate
```
From this point on, it should be sufficient to follow the [Adafruit tutorial](https://learn.adafruit.com/adding-a-real-time-clock-to-beaglebone-black?view=all).