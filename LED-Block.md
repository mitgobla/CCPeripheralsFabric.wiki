# LED Block

Illuminated block that can be changed to the 16 colors of Minecraft

## Recipe

![LED Block Recipe](https://raw.githubusercontent.com/mitgobla/CCPeripheralsFabric/main/docs/recipes/blocks/led_machine.png)

## Usage
```lua
led_block = peripheral.wrap("left")
led_block.setColor(0)
```

## Documentation

### `.setColor(integer color)`

Set the color of the LED block.

Color is 0-15.

0. White
1. Orange
2. Magenta
3. Light Blue
4. Yellow
5. Lime
6. Pink
7. Gray
8. Light Gray
9. Cyan
10. Purple
11. Blue
12. Brown
13. Green
14. Red
15. Black
