# Setting up your Raspberry Pi to be a Document Scanner

## Install Raspbian to an SD card

## Rename the Raspberry Pi's hostname

## Configure the LCD screen

    # @file: /boot/config.txt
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

    pi@raspberrypi:~ $ sudo apt-get install vim subversion screen libsane-dev

