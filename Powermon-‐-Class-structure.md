```mermaid
---
title: Powermon
---
classDiagram
  direction LR
  Device "1" --o "1" Port 
  Device "1" --o "1" MqttBroker
  Device "1" --o "*" Command
  class Device{
    name
    device_id
    model
    manufacturer
    commands: list[Command]
    port: Port
    mqtt_broker: MqttBroker
    add_command(Command)
    run()
  }
  class Port{
    protocol: Protocol
    run_command(Command)
    send_and_receive(Command) "called from run_command"
  }
  class Protocol{
    protocol_id: str
    command_definitions: dict[int, CommandDefinition]
    add_command_definitions(command_definitions_config, result_type)
    get_command_definition(command: str) -> CommandDefinition
    get_full_command(command: str) -> bytes
  }
  Port "1" --o "1" Protocol
  class Command{
    code: str
    type: str
    override: dict
    outputs: list[Output]
    trigger: Trigger
    command_definition: CommandDefinition
    is_due() -> bool
    build_result(raw_response: bytes, protocol: Protocol) -> Result
  }
  Command "1" --o "*" Output
  Command "1" --o "1" Trigger
  Command "1" --o "1" CommandDefinition
  class CommandDefinition{
    code
    description
    help_text: str
    result_type: ResultType
    reading_definitions: list[ReadingDefinition]
    test_responses: list
    regex: str
    get_reading_definition(lookup: str|int) -> ReadingDefinition
  }
```

- `Device.run()` is called in a loop, checking if `Command.is_due()`, if it is the command is run with `Device.port.run_command(Command)`
- this returns a `Result`, which is build in `Port` with `Command.build_result(raw_response, Protocol)`
- Command.build_result()` then:
    - checks response is valid: `protocol.check_valid(raw_response)`
    - checks crc is correct: `protocol.check_crc(raw_response)`
    - trims the response: `protocol.trim_response(raw_response)`
    - splits response into individual values: `protocol.split_response(trimmed_response, self.command_definition)`
    - builds the result:
    - ```python
        result = Result(
            result_type=self.command_definition.result_type,
            command_definition=self.command_definition,
            raw_response=raw_response,
            responses=responses
        )

