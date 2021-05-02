# LivingEntityType

Represents a living entity from the world.

## Documentation

### `.getName()`

Returns the entity's name.

### `.getIdentifier()`

Returns the entity's identifier.

For example, a sheep would return `minecraft:sheep`

### `.getCustomName()`

Returns the entity's custom name, given from a nametag.

Returns `.getName()`'s output if there is no custom name.

### `.getHealth()`

Returns the entity's current health.

### `.getMaxHealth()`

Returns the entity's maximum health.

### `.isHostile()`

Returns if the entity is a hostile one or not.

### `.toTable()`

Returns a table representation of this entity.