# powermon
## config file 1st level items
powermon expects the configuration to be in yaml and stored in a file that is specified to the command with the `-C` argument
powermon is built to run one instance per device (inverter / bms / shunt etc) and thus has one port and one protocol defined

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
  name: Inverter_6
  id: 123456789
  model: 1012LV-MK
  manufacturer: MPP-Solar
  port:
    path: /dev/ttyUSB0
    type: serial
    protocol: PI30
```