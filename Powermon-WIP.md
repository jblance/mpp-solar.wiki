# Application Flow #
- Build a `Device`, add `Command` objects (inc override)
- Device has `Port` which has `Protocol`

`Protocol` object has:
- protocol id
- dict of command definitions, ie definitions of all the supported commands for this protocol
and functions to:
- add / remove / count / get command definitions
- check validity / crc / trim / split response

`Port` has `run_command` which uses `send_and_receive` which returns a `Result`

`Command` object has:
- command code
- command type
- command definition `CommandDefinition` ie definition for this command only
- trigger
- outputs
- overrides

`CommandDefinition` (part of Command) has:
- 

Result has:


# code flow #
* device is built from config (including port `port_from_config(config.get("port"))`)
* commands added to device `device.add_command(Command.from_config(command_config))`
  * add_command gets the command definition from the protocol `self.port.protocol.get_command_with_command_string(command.code)`
  * also sets device_id `command.set_device_id(self.device_id)`
* `device.run` is called
  * for commands that need to run `command.is_due()`
    * `result: Result = self.port.run_command(command)`
    * `result.device_id = self.device_id`
    * for each output: `output.process(result=result, mqtt_broker=self.mqtt_broker)`

## `port.run_command` ##
* run command and return result
* [port.run_comand] `result = self.send_and_receive(command)`
* gets response from device, then:
* [port.send_and_receive] `result = command.build_result(raw_response=response_line, protocol=self.get_protocol())`
```python
     # command.build_result
        trimmed_response = protocol.check_response_and_trim(raw_response)
        result = Result(
            self.code, result_type=self.command_definition.result_type,
            reading_definitions=self.get_reading_definitions(),
            parameters=self.command_definition.parameters, raw_response=trimmed_response
        )
```

## `output.process` ##
```
- the device sends data (a result with a ResultType eg: ResultType.INDEXED)
      - with one or more values (responses, each with a ResponseType eg: ResponseType.INT)
      - these are converted to useful data (readings, each with a ReadingType eg ReadingType.WATTS )
```