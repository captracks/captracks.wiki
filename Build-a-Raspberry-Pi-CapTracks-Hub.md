### Build a Raspberry Pi CapTracks Hub

This tutorial will walk you through building a Raspberry Pi (3, 4 or 5) client for CapTracks that uploads sensor data.  We're using the [SHT30 Temperature And Humidity Sensor](https://www.adafruit.com/product/5064) and the folks at [adafruit.com](https://www.adafruit.com) sell these along with weatherproof options and it's also where we buy are Raspberry Pi Boards from. 

https://learn.adafruit.com/circuitpython-on-raspberrypi-linux/installing-circuitpython-on-raspberry-pi

https://learn.adafruit.com/adafruit-sht31-d-temperature-and-humidity-sensor-breakout/python-circuitpython


The first thing I did when getting started, was to image a micro SD Card with the Raspberry Pi OS. I chose a headless OS which means it doesn't have a desktop environment and I use SSH to remote into the Pi to install software. 

Starting from a fresh OS install, run the following commands to install the software you need:

```
sudo apt update && sudo apt upgrade -y
#sudo apt-get install -y python-smbus
sudo apt-get install -y python3-pip
#sudo apt-get install -y i2c-tools
sudo apt install --upgrade python3-setuptools
sudo apt install python3.11-venv
python -m venv env --system-site-packages
sudo rm /usr/lib/python3.11/EXTERNALLY-MANAGED
cd ~
pip3 install --upgrade adafruit-python-shell
sudo raspi-config nonint do_i2c 0
sudo raspi-config nonint do_spi 0
sudo raspi-config nonint do_serial_hw 0
sudo raspi-config nonint do_ssh 0
sudo raspi-config nonint do_camera 0
sudo raspi-config nonint disable_raspi_config_at_boot 0
sudo apt-get install -y i2c-tools libgpiod-dev python3-libgpiod
pip3 install --upgrade RPi.GPIO
pip3 install --upgrade adafruit-blinka
sudo pip3 install adafruit-circuitpython-sht31d
```

run `raspi-config` and enable the I2C interface 

While you're in there, it's also a good idea to select to "expand your filesystem" under the advanced menu so you'll be able to use your entire SD card.

