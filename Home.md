# Getting Started

<details>
<summary>Gradle (Kotlin)</summary>

```kts
repositories {
    maven("https://maven.pvphub.me/releases")
}
```
```kts
dependencies {
    compileOnly("com.mattmx:ktgui:2.0")
}
```
</details>

<details>
<summary>Maven</summary>

```html
<repository>
  <id>pvphub-releases<id/>
  <name>PvPHub Development<name/>
  <url>https://maven.pvphub.me/releases<url/>
<repository/>
```
```html
<dependency>
  <groupId>com.mattmx<groupId/>
  <artifactId>ktgui<artifactId/>
  <version>${version}<version/>
<dependency/>
```
</details>

[View other dependency managers](https://maven.pvphub.me/#/)

To avoid issues, make sure you do **not** shade KtGUI, and instead [**download the plugin here**](https://github.com/Matt-MX/KtPaperGui/actions/workflows/build.yml); under the **Artifacts** section, download `build-outputs`.

You are also required to provide the Kotlin Standard Library your self,
I recommend you do this with the use of [this plugin](https://modrinth.com/plugin/mckotlin)

In the `onEnable()` function of the main class of your plugin, make sure to call
```kotlin
GuiManager.init(this)
```
Where `this` is the plugin instance.

# Creating a GUI

To create a GUI, we can either extend `GuiScreen`, or build it dynamically from DSL or otherwise.

The `!` bang operator we are using in this example simply calls `String#component`, translating color codes and formatting, converting your `String` into a `Component`, which are required in Paper.

### Extending GuiScreen
```kotlin
class CustomAnvilGUI : GuiScreen(!"Example GUI", type = InventoryType.ANVIL) {

}
```

```kotlin
val guiWithTwoRows = gui {
    title = !"Example GUI"
    rows = 2
}
```

# Adding buttons

You can add anything extending `GuiButton` to a screen.

To look at labelled gui slots, look [here](https://wiki.vg/Inventory).

```kotlin
class CustomGUI : GuiScreen(!"Example GUI", 4) {
    init {
        GuiButton(Material.DIRT) named !"&7Foo" slot 0 childOf this

        // alternatively:
        button(Material.DIRT) {
            named(!"&7Foo")
        } slot 0
    }
}
```

Make sure to include `childOf` in order to register the button to the GUI. The `GuiScreen#button()` method will do it for you.

# Adding Click events.

We've made a button, now let's add some interactivity.

```kotlin
class CustomGUI : GuiScreen(!"Example GUI", 4) {
    init {
        GuiButton(Material.DIRT)
            .click {
                ClickType.LEFT + ClickType.RIGHT {
                    player.sendMessage(!"&cHello, world")
                    material(Material.DIAMOND) // Set material to diamond
                    update() // Apply new item
                }
            } named !"&7Foo" slot 0 childOf this
    }
}
```

# Opening the GUI

```kotlin
CustomGUI().open(player)
```

# Creating custom GUI button components

To get started, create a new class extending `GuiButton`.

If you wish to support [Signals](https://google.com) extend `SignalButton`

```kotlin
class LockedGuiButton() : GuiButton() {

}
```

This object can now already be added to GUIs with the same functionality as a normal `GuiButton` object.

Let's add some custom functionality.

```kotlin
class LockedGuiButton() : GuiButton() {
    private var clicked = false

    override fun thisClicked(e: ButtonClickedEvent) {
        if (clicked) return
        clicked = true
        item = (KT ib Material.STONE named !"&7Unavailable").build()
        update()
        super.thisClicked(e)
    }
}
```

We have created a button that can only be used once, now let's put it into a GUI.

