# Fan Machine

Pushes entities in front of the fan up to 5 blocks.

## Recipe
```
 I
IFI
 I
```

I = Iron Ingot

F = Fan Blade

_Fan Blade:_

```
 N 
NRN
 N
```

N = Iron Nugget

R = Redstone Dust

## Usage
```lua
fan_machine = peripheral.wrap("left")
-- Get the current state of the fan
state = fan_machine.state()
-- Turn the fan on/off
state = fan_machine.toggle()
```

## Documentation

### `.state()`

Returns a boolean of the current state of the fan.

### `.toggle()`

Returns a boolean of the current state of the fan, after toggling its state.