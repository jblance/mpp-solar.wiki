# Setting up development environment #
_example from fresh raspbian install_
* install pip `sudo apt-get install python3-pip`
* install poetry `sudo apt-get install python3-poetry`
* install git `sudo apt-get install git`

# Developing mppsolar #
* clone repo `git clone git@github.com:jblance/mpp-solar.git`
* cd into folder `cd mpp-solar`
* activate poetry virtual environmnet `poetry shell`
* install editable version of mppsolar `pip install -e .`
* test `mppsolar -v`


# Getting the latest development version from github #
`pip install -e "git+https://github.com/jblance/mpp-solar.git#egg=mppsolar"`

