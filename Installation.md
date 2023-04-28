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

# Developing mppsolar #
* install poetry `sudo pip install poetry`
* clone repo `git clone git@github.com:jblance/mpp-solar.git`
* cd into folder `cd mpp-solar
* activate poetry virtual environmnet `poetry shell`
* install editable version of mppsolar `pip install -e .`
* test `mppsolar -v`


# Getting the latest development version from github #
`sudo pip install -e "git+https://github.com/jblance/mpp-solar.git#egg=mppsolar"`

# Developing using Docker on raspberry pi #
__on a fresh raspbian lite install__
* install git `sudo apt-get install git`
* install docker `curl -fsSL https://get.docker.com -o get-docker.sh` and then `sudo sh get-docker.sh`
* allow current user to run containers `sudo usermod -aG docker [user_name]`
* ensure you have setup ssh key for git https://docs.github.com/en/authentication/connecting-to-github-with-ssh
* clone repo `git clone git@github.com:jblance/mpp-solar.git`
* ...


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

# Run mpp-solar using Docker #
__created / tested by [Rob Wolff](https://github.com/robwolff3)__

1. Download the [Dockerfile here](https://github.com/jblance/mpp-solar/blob/master/docs/service/Dockerfile) or copy and paste below to the Docker server you want to run the mpp-solar container on:
```
FROM python:3.10.4-slim-bullseye
RUN apt update
RUN apt-get install -y pkg-config libsystemd-dev gcc
RUN pip install paho-mqtt systemd-python mppsolar
WORKDIR "/etc/mpp-solar"
CMD mpp-solar -C mpp-solar.conf --daemon
```

2. In the same folder as the Dockerfile run `docker build -t mpp-solar .` to build the container.

3. Create a config file called `mpp-solar.conf` where the rest of your docker config files are stored. Reference the mpp-solar config file [documentation here](https://github.com/jblance/mpp-solar/blob/master/docs/configfile.md) or see mine as an example below:
```
[SETUP]
pause=1
mqtt_broker=MQTTHOST
mqtt_user=MQTTPASS
mqtt_pass=MQTTUSER

[LVX6048WP]
port=/dev/ttyUSB0
protocol=PI17
command=GS#PS
tag=mpp
outputs=hass_mqtt
```

4. Run the container using Docker command:
```
$ docker run -d --name=mpp-solar \
    --restart unless-stopped \
    -v ${CONFIGDIR}/mpp-solar:/etc/mpp-solar \
    --device /dev/ttyUSB0:/dev/ttyUSB0 \
    --privileged \
    mpp-solar
```
   Or run the container using Docker Compose:
```
version: '3'
services:
 mpp-solar:
   image: mpp-solar
   container_name: mpp-solar
   privileged: true
   restart: unless-stopped
   volumes:
     - ${CONFIGDIR}/mpp-solar:/etc/mpp-solar
   devices:
     - /dev/ttyUSB0:/dev/ttyUSB0
```
