# Crop Sensor

Get information about the number of crops and their maturity in front of the sensor. 

Detects a standard farm of 9x9 size. Works with any plantable crop (wheat, potatoes, carrots, etc.).

![Example Farm](https://imgur.com/BCXijEo.png)

## Recipe
![Crop Sensor Recipe](https://raw.githubusercontent.com/mitgobla/CCPeripheralsFabric/main/docs/recipes/blocks/crop_sensor.png)

## Usage
```lua
crop_sensor = peripheral.wrap("left")
crop_count = crop_sensor.getCropCount()
mature_crop_count = crop_sensor.getMatureCropCount()

percentage_grown = math.floor((mature_crop_count/crop_count)*100) .. "%"
```

## Documentation

### `.getCropCount()`

Returns an integer of the total crops planted in the 9x9 area.

### `.getMatureCropCount()`

Returns an integer of the total crops fully grown in the 9x9 area.

### `.showCrops()`

Particles are briefly displayed above the crops that the sensor can detect in the 9x9 area. Useful for debugging.
