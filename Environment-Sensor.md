# Environment Sensor

Get information about the environment in front of the sensor.

## Recipe

![Environment Sensor Recipe](https://raw.githubusercontent.com/mitgobla/CCPeripheralsFabric/main/docs/recipes/blocks/environment_sensor.png)

## Usage
```lua
env_sensor = peripheral.wrap("left")
data = env_sensor.getData()
```

## Documentation

### `.getData()`

Returns table of key values:

- `time`: World Time
- `daytime`: Daytime boolean
- `dimension`: Dimension
- `biome`: Biome
- `raining`: Raining boolean
- `light_level`: Light Level
- `thunder`: Thundering boolean
- `moon_phase`: Current moon phase
- `sky_angle`: Current sky angle