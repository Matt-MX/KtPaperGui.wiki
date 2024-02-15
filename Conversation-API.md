Conversations can be used to get larger inputs from players than we can from other methods like Anvil GUI inputs.

KtGUI brings a robust and adaptable yet lightweight api to the table.

To start a conversation:

```kotlin
// `plugin` arg is optional, by default, KtGUI will use `GuiManager.owningPlugin`
conversation(plugin) {

}.begin(conversable)
```

**Please Note**

By default, when a conversation begins, KtGUI will attempt to **close the current GUI** that the user has open. You can disable this by changing `closeGuiOnStart` to `false`.

Additionally, KtGUI will attempt to **re-open the previously open GUI** once the conversation has ended. You can disable this by changing `openGuiOnEnd` to `false`.

## Getting inputs
KtGUI comes built-in with the following inputs:
- `getString` Gets a simple string
- `getChoice` Gets a string input, from a specified choice of strings
- `getRegExp` Gets a string that matches a given regex
- `getEnum` Gets an enum value by name
- `getInteger`
- `getLong`
- `getDouble`
- `getFloat`

To