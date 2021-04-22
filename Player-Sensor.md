# Player Sensor

Get count of players in a 16 block radius of the sensor.

## Recipe
```
III
IEI
III
```

I = Iron Ingot

E = Ender Eye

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

Returns a list of strings (player names) that are in range of the sensor.