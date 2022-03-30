This will detail each part of the [config.yml](https://github.com/Echological/Combat-Log/blob/main/src/main/resources/config.yml) used for the configuration of the plugin

# [Combat Time](https://github.com/Echological/Combat-Log/blob/main/src/main/resources/config.yml#L1)

The `combat-time` value is a number that represents the number of ticks that a player will be in combat for

> Remember: 20 ticks = 1 second

# [Update Interval](https://github.com/Echological/Combat-Log/blob/main/src/main/resources/config.yml#L4)

The `update-interval` value is a number that represents the number of ticks between update cycles, aka how often to send the status message (action bar)

# [Combat](https://github.com/Echological/Combat-Log/blob/main/src/main/resources/config.yml#L7)

The `Combat` section is a section that contains everything that happens during combat

## [Disabled Commands](https://github.com/Echological/Combat-Log/blob/main/src/main/resources/config.yml#L10)

The `disabled-commands` section contains information about what commands to disable during combat, and the message to send

This section has two parts, `commands` and `message`

- `commands` - a list of text values that represent the commands to block
- `message` - a text value containing the message to send when a player runs a blocked command during combat

Placeholders for `message`: 
- `%command%` - the name of the command that was used

An example of a list of the commands is:
```yml
commands:
    - command1
    - command2
    - command3
```
**OR**
```yml
commands: [command1, command2, command3]
```

Either of those formats work, just make sure to input the commands you wish to use, you do not have to use 3, you can make as many or as few (at least 1 if you're using it) as you wish

## [Enter](https://github.com/Echological/Combat-Log/blob/main/src/main/resources/config.yml#L17)

The `enter` section contains configuration values for what messages to send when a player enters combat

This section has two parts, `action-bar` and `chat`:

- `action-bar` - a text value that represents the message to send to the action bar, leave blank for no message
- `chat` - a text value that represents the message to send to the chat, leave blank for no message

## [Update](https://github.com/Echological/Combat-Log/blob/main/src/main/resources/config.yml#L21)

The `update` section contains configuration for what messages to send when a player's combat timer updates (based on the [Combat Time](#Combat-Time))

This section has two parts, `action-bar` and `chat`:

- `action-bar` - a text value that represents the message to send to the action bar, leave blank for no message
- `chat` - a text value that represents the message to send to the chat, leave blank for no message

Placeholders:
- `%time%` - represents the amount of time (in seconds) they need to wait

## [Out](https://github.com/Echological/Combat-Log/blob/main/src/main/resources/config.yml#L26)

The `out` section contains configuration for what messages to send when a player is out of combat

This section has two parts, `action-bar` and `chat`:

- `action-bar` - a text value that represents the message to send to the action bar, leave blank for no message
- `chat` - a text value that represents the message to send to the chat, leave blank for no message

# [Action](https://github.com/Echological/Combat-Log/blob/main/src/main/resources/config.yml#L32)

The `Action` section is a section that represents the actions to run when a player disconnects whilst in combat

This section has three parts, `commands`, `kill` and `chat`

- `commands` - a list of commands that will be run when the player leaves
- `kill` - a boolean (true/false) value that determines if the player should be killed
- `chat` - a text value that will be broadcasted when the player leaves

Placeholders:
- `%player%` - the name of the player who left

An example of a list of commands is:
```yml
commands:
    - ban %player%
    - command 2
    - ...
```
**OR**
```yml
commands: [ban %player%, command 2, ...]
```

> Note: If you have `kill` set to `true`, I would advise that you turn on inventory drops on death, so that their items will drop

***

That is all for the configuration of the config file