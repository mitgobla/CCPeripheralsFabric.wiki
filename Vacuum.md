# Vacuum

Sucks in literally anything in a 4x4x4 area around it. Be careful! 

You'll need to make your own ways of picking up items, such as hoppers.

## Recipe

![Vacuum Recipe](https://raw.githubusercontent.com/mitgobla/CCPeripheralsFabric/main/docs/recipes/blocks/vacuum_machine.png)

## Usage
```lua
vacuum_block = peripheral.wrap("left")
vacuum_block.toggle()
```

## Documentation

### `.state()`

Returns a boolean of the current state of the fan.

### `.toggle()`

Returns a boolean of the current state of the fan, after toggling its state.
