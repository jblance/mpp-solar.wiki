# Latest Stable Version #
__use this approach unless you know what you are getting yourself into__

`sudo pip install mppsolar`

# Using a virtual environment #
__recommended if testing new features / release__
for when you want to keep the install and dependencies separate from the rest of the environment
* create venv folder `mkdir ~/venv`
* create venv `python3 -m venv ~/venv/mppsolar`
    * might need python3-venv installed
* activate venv `source venv/mppsolar/bin/activate` (needed each time before using)
* pip install from git `pip install -e "git+https://github.com/jblance/mpp-solar.git#egg=mppsolar"` (only needed if the code is updated)

# Using Docker #
* pull image `$ docker pull jblance/mppsolar`
* run commands `$ docker run --rm --device=/dev/hidraw0 jblance/mppsolar mpp-solar -p /dev/hidraw0 -P pi30max -c QPI`

# Developing mppsolar #
* install poetry `sudo pip install poetry`
* clone repo `git clone git@github.com:jblance/mpp-solar.git`
* cd into folder `cd mpp-solar
* activate poetry virtual environmnet `poetry shell`
* install editable version of mppsolar `pip install -e .`
* test `mppsolar -v`


# Getting the latest development version from github #
`sudo pip install -e "git+https://github.com/jblance/mpp-solar.git#egg=mppsolar"`

# Ubuntu Install example #
__created / tested by Dalibor Majksner__

1. Install OS
2. Install updates
3. Do not ever install Python2 on Ubuntu 20.04. You will regret it.
4. Install python3 updates if any
5. Install python3-pip
6. Install MQTT
7. Install paho-mqtt
8. Install python3-systemd
9. Install InfluxDB
10. Install Telegraf
11. Install Grafana (follow install steps on Grafana.com)
12. Reboot for good luck!!!!!!
13. Most likely will have to disable power saving features for USB ports to
avoid issues in picture below. Does not have easy workaround or menu
settings.
![USB power saving issues](https://user-images.githubusercontent.com/1266998/215593075-7ffa5802-f4f5-4734-bae4-f180365f0978.jpg)
14. Install mpp-solar from jblance github page. Follow instructions

