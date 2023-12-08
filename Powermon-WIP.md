# Application Flow #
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

## `output.process` ##


