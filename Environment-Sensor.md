# Environment Sensor

Get information about the environment in front of the sensor.

## Recipe
```
III
IRI
III
```

I = Iron Ingot

R = Redstone Dust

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