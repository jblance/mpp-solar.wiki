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

