### Build a Raspberry Pi CapTracks Hub

This tutorial will walk you through building a Raspberry Pi (3, 4 or 5) client for CapTracks that uploads sensor data. 

The first thing I did when getting started, was to image a micro SD Card with the Raspberry Pi OS. I chose a headless OS which means it doesn't have a desktop environment and I use SSH to remote into the Pi to install software. 

Starting from a fresh OS install, run the following commands to install the software you need:

```
sudo apt update && sudo apt upgrade -y


```

run `raspi-config` and enable the I2C interface 

While you're in there, it's also a good idea to select to "expand your filesystem" under the advanced menu so you'll be able to use your entire SD card.

