# Entity Sensor

Get information about entities in a 4x4x4 area around the sensor.

## Recipe

![Entity Sensor Recipe](https://raw.githubusercontent.com/mitgobla/CCPeripheralsFabric/main/docs/recipes/blocks/entity_sensor.png)

## Usage
```lua
entity_sensor = peripheral.wrap("left")
entity_count = entity_sensor.getEntityCount()
entity_types = entity_sensor.getEntities()
```

## Documentation

### `.getEntityCount()`

Returns an integer of entities in range.

### `.getEntities()`

Returns a table populated with [LivingEntityType](https://github.com/mitgobla/CCPeripheralsFabric/wiki/LivingEntityType) that are in range.