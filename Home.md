# Setting up your Raspberry Pi to be a Document Scanner

## Install Raspbian to an SD card

## Rename the Raspberry Pi's hostname

    pi@raspberrypi:~ $ cat /etc/hostname
    piscanner

    pi@raspberrypi:~ $ cat /etc/hosts
    ...
    127.0.1.1       piscanner
    ...

## Configure the LCD screen

    pi@raspberrypi:~ $ cat /boot/config.txt
    ...
    # uncomment if hdmi display is not detected and composite is being output
    hdmi_force_hotplug=1
    
    # uncomment to force a specific HDMI mode (this will force VGA)
    hdmi_group=2
    hdmi_mode=2
    hdmi_mode=87
    hdmi_cvt=1024 600 60 3 0 0 0
    ...

## Software installation

    pi@raspberrypi:~ $ sudo apt-get install vim subversion screen libsane-dev libsane-hpaio

