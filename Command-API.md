# Declarative

Introduced in @1.4.0, declarative commands allow you to create commands with vast customization and extensibility, while keeping minimal code.

We can create the declarative command via a string, or a chain command.

Let's begin by making a `/msg` command with two arguments

```kt
// Chain declaration
val player by argument<Player>("player")
val msg by argument<String>("string", true)
("msg" / player / msg) {
    runs<CommandSender> {
        // Make sure to invoke the arguments to get their values.
        player().sendMessage(!"[${sender.name} -> Me]: ${msg()}")
    }
} register this
```

```kt
// Complete string declaration (Not recommended)
"/mgs <player:player!> <msg:string...>" {
    runs<CommandSender> {
        val player by argument<Player>()
        val msg by argument<String>()
        player.sendMessage(!"[${sender.name} -> Me]: ${msg}")
    }
} register this
```
## Sub commands


## Suggestions

When specifying an argument type, KtGui will attempt to do tab suggestions and try to get the value of a provided argument by using the `CommandSuggestionRegistry`.

If we had a list of `Dog` objects which hold a `name` property, we can use the `SimpleCommandSuggestion` class.

```kt
class Dog(val name: String)

val dogs = arrayListOf(Dog("Foo"), Dog("Bar"))

fun getDogs() = dogs

CommandSuggestionRegistry.register(
    "dog_name",
    SimpleCommandSuggestion(Dog::name, ::getDogs)
)

// ...

val dog by argument<Dog>("dog_name")
("pet" / dog) {
    runs<CommandSender> {
        reply(!"Petted ${dog().name}")
    }
} register this
```

# Simple/Raw