KtGui now has it's own Scheduling system, found in `scheduling.kt`.

## Usage

## Task Trackers
Often you might want to have "pools" of tasks that depend on each other, and cancel each other.

KtGui 2.0 introduces the class `TaskTracker`, allowing you to create tasks that are stored in a list, and removed when completed.
Any tasks created in that object will be remembered, and can be cancelled later.

An example usage would be of if you are using a "game state" system.

```kt
class Game {
  val tasks = TaskTracker()
  var state = GameState.INACTIVE
    set(value) {
      tasks.cancelAll()
      field = value
    }

  fun countdown() {
    state = GameState.COUNTDOWN
    tasks.runAsyncRepeat(20L) {
      if (iterations == 10) {
        start()
      } else {
        Bukkit.getOnlinePlayers().forEach { it.sendMessage(Component.text("Countdown ${10 - iterations}s")) } 
      }
    }
  }

  fun start() {
    // Will automatically cancel the task in `coundown` and any others.
    state = GameState.ACTIVE

   // your code ...
  }

  fun cancelGame() {
    tasks.cancelAll()
  }
}