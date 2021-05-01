# ItemType

Represents an item from the world.

## Documentation

### `.getName()`

Returns the identifier of the item.

For example, stone would return `minecraft:stone`.

### `.getCustomName()`

Returns the custom name of the item if it has one, otherwise the result of `.getName()` is returned.

### `.getCount()`

Returns the number of this item that was present in the stack.

### `.getMaxCount()`

Returns the largest number of this item that can be in a stack.

### `.getDamage()`

Returns the damage taken on the item.

Zero is returned if the item does not take damage, or no damage has been taken yet.

### `.getMaxDamage()`

Returns the maximum damage the item can take.

Zero is returned if the item cannot take damage.

### `.isEnchanted()`

Returns a boolean of the item being enchanted or not.

### `.toTable()`

Returns a table representation of this item.