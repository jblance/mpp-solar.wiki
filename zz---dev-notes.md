# powermon
## config file 1st level items
- powermon expects the configuration to be in yaml and stored in a file that is specified to the command with the `-C` argument
- powermon is built to run one instance per device (inverter / bms / shunt etc) 
    - thus has exactly one port and one protocol defined

```yaml
device        # specifies device details incl port and protocol
commands      # an array of commands and command configurations including output configs for each command
mqttbroker    # details of the mqttbroker
api           # details of the api
daemon        # configuration of the daemon
loop_duration # how many seconds between loop runs, or 'once' to only run once
```
## device
example config for a serially attached (likely USB to TTL or RS232 adapter) inverter from MPP-Solar
```yaml
device:                    # required, but will create a test device with protocol PI30 if missing
  name: Inverter_6         # required, defaults to "unnamed_device" if not supplied
  id: 123456789            # optional, normally serial number
  model: 1012LV-MK         # optional
  manufacturer: MPP-Solar  # optional
  port:                    # required
    type: serial           # required
    path: /dev/ttyUSB0     # optional, may be required depending on port type
    protocol: PI30         # required, defaults to PI30 if not supplied
```
