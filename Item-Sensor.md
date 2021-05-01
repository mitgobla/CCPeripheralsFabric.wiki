# Item Sensor

Get count of items in a 8x1x8 area around the sensor

## Recipe

![Item Sensor Recipe](https://raw.githubusercontent.com/mitgobla/CCPeripheralsFabric/main/docs/recipes/blocks/item_sensor.png)

## Usage
```lua
-- Wrap example
item_sensor = peripheral.wrap("left")
count = item_sensor.getItemCount()

-- os.pullEvent example
-- waits for at least 1 item in area.
event, attachment, item_count = os.pullEvent("item_sensor")
print(item_count)
```

## Documentation

### `.getItemCount()`

Returns an integer of items in the area.

### `.getItems()`

Returns a table populated with [ItemType](https://github.com/mitgobla/CCPeripheralsFabric/wiki/ItemType).