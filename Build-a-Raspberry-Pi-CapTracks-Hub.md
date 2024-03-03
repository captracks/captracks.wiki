### Build a Raspberry Pi CapTracks Hub

This tutorial will walk you through building a Raspberry Pi (3, 4 or 5) client for CapTracks that uploads sensor data. 

The first thing I did when getting started, was to image a micro SD Card with the Raspberry Pi OS. I chose a headless OS which means it doesn't have a desktop environment and I use SSH to remote into the Pi to install software. 

Starting from a fresh OS install, run the following commands to install the software you need:

```
sudo apt update && sudo apt upgrade -y


```