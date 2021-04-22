# Chatbox Machine

Sends messages in chat or above the hotbar to all players in a range of 32 blocks of the machine.

## Recipe
![ChatBox Recipe](https://raw.githubusercontent.com/mitgobla/CCPeripheralsFabric/main/docs/recipes/blocks/chatbox_machine.png)

## Usage
```lua
chatbox_machine = peripheral.wrap("left")
-- Send a message in the chat
sent = chatbox_machine.sendMessage("Hello World")
-- Display a message above the hotbar
sent = chatbox_machine.sendMessage("Hello World", true)
```

## Documentation

### `.sendMessage(String message, OptionalBoolean hotbar)`

Sends the passed `message` to the chat. 

If the optional parameter `hotbar` is passed with true, the message will instead be displayed above the hotbar.

Returns a boolean if the message sent to any players.
