# Player Sensor

Get count of players in a 16 block radius of the sensor.

## Recipe

![Player Sensor Recipe](https://raw.githubusercontent.com/mitgobla/CCPeripheralsFabric/main/docs/recipes/blocks/player_sensor.png)

## Usage
```lua
-- Wrap example
player_sensor = peripheral.wrap("left")
player_count = player_sensor.getPlayerCount()
player_names = player_sensor.getPlayers()

-- os.pullEvent example
-- Waits for at least 1 player in range.
local event, attachment, player_count = os.pullEvent("player_sensor")
print(player_count)
```

## Documentation

### `.getPlayerCount()`

Returns an integer of players in range.

### `.getPlayers()`

Returns a table populated with [PlayerType](https://github.com/mitgobla/CCPeripheralsFabric/wiki/PlayerType).