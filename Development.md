# Setting up a new development environment #
_example from fresh raspbian install_
* install pip `sudo apt-get install python3-pip`
* install poetry `sudo apt-get install python3-poetry`
* install git `sudo apt-get install git`
* generate a ssh key
* add key to your git repo

# Developing mppsolar #
* clone repo (use your clone of the mpp-solar repo) `git clone git@github.com:jblance/mpp-solar.git`
* cd into folder `cd mpp-solar`
* activate poetry virtual environmnet `poetry shell`
  * if you get the `Failed to create the collection: Prompt dismissed..` error, try installing and disabling the keyring
  * `pip install keyring`
  * `python -m keyring --disable`
* install dependancies `poetry install --no-root --with dev`
* install editable version of mppsolar `pip install -e .`
* test `mppsolar -v`, should give the `-dev` version, eg
```
Solar Device Command Utility, version: 0.16.14-dev, python version: 3.11.2
```


# Getting the latest development version from github #
`pip install -e "git+https://github.com/jblance/mpp-solar.git#egg=mppsolar"`

