# This will be revisited soon, as I'm not happy with the messy code it leads to.

# Creating a conversation

We've made the Bukkit Conversation API even easier.

We can start a conversation by calling `conversation(plugin)`

```kotlin
// where plugin is the plugin instance
conversation(plugin) {

}
```

# Adding Prompts

We support every type of prompt.

- stringPrompt
- messagePrompt
- numericPrompt
- fixedPrompt
- playerPrompt

We can add prompts to our conversation like so.

```kotlin
conversation(plugin) {
    stringPrompt("What's your name") { context, input ->
        if (input.lowercase() == "matt") {
            context.fromWhom.sendRawMessage("Oh hey matt!")
        } else context.forWhom.sendRawMessage("Pleased to meet you!")
    }
    numericPrompt("How old are you?", "Sorry you need to be 18-50", (18..50).toList()) { context, i ->
        c.fromWhom.sendRawMessage("You're ${i} years old!")
    }
}
```

The order you provide the prompts in is the order they are executed in.

# Ending a conversation

The Conversation API allows the user to end the conversation with a certain input.

```kotlin
conversation(plugin) {
    stringPrompt("What's your name") { context, input ->
        if (input.lowercase() == "matt") {
            context.fromWhom.sendRawMessage("Oh hey matt!")
        } else context.forWhom.sendRawMessage("Pleased to meet you!")
    }
    // This isn't needed, the plugin will add an empty one by default.
    finish("Ending conversation") {
        // do something
    }
}.exitOn("exit")
// if the player types "exit", we end the conversation
```

# Abandoned callback

We can listen for the conversation callback by doing the following

```kotlin
conversation(plugin) {
    stringPrompt("What's your name") { context, input ->
        if (input.lowercase() == "matt") {
            context.fromWhom.sendRawMessage("Oh hey matt!")
        } else context.forWhom.sendRawMessage("Pleased to meet you!")
    }
}.abandon {
    context.forWhom.sendRawMessage("Conversation abandonned!")
}.exitOn("exit")
```

# Building a conversation / starting it

To build the conversation we can call `.build(player)`

Finally to start it call `.begin()`

```kotlin
conversation(plugin) {
    stringPrompt("What's your name") { context, input ->
        if (input.lowercase() == "matt") {
            context.fromWhom.sendRawMessage("Oh hey matt!")
        } else context.forWhom.sendRawMessage("Pleased to meet you!")
    }
}.abandon {
    context.forWhom.sendRawMessage("Conversation abandonned!")
}.exitOn("exit").build(player).begin()
```