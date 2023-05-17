# powermon configuration
## config file 1st level items
```yaml
device       # specifies device details incl port and protocol
commands     # an array of commands and command configurations including output configs for each command
mqttbroker   # details of the mqttbroker
api          # details of the api
daemon       # configuration of the daemon
```
## device
eg config
```yaml
device:
  id: 123456789
  model: 1012LV-MK
  manufacturer: MPP-Solar
  port:
    path: /dev/ttyUSB0
    type: serial
    protocol: PI30
```