# Code style

We follow the official [GDScript style guide](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html). This page covers the things it leaves open, plus a few rules we want to enforce.

## Naming

| What | Style | Example |
|---|---|---|
| Files and folders | `snake_case` | `hand_tracker.gd`, `hand_tracker.tscn` |
| Classes (`class_name`) and nodes | `PascalCase` | `HandTracker` |
| Functions and variables | `snake_case` | `get_head_position()` |
| Constants and enum values | `CONSTANT_CASE` | `MAX_DEPTH` |
| Signals | `snake_case`, past tense | `hand_lost`, `head_moved` |
| Private members | leading `_` | `_last_position` |

Name a script after the scene it belongs to: `hand_tracker.tscn` goes with `hand_tracker.gd`.

## Static typing

Type everything: variables, parameters, return values.

```gdscript
var speed: float = 2.0
var tracker := HandTracker.new()  # := is fine when the type is obvious

func move(delta: float) -> void:
	position.x += speed * delta
```

To have the editor flag untyped code, enable *Project Settings → Debug → GDScript → Untyped Declaration* (set it to Warn).

## Communication between modules

- **Call down, signal up.** A parent can call methods on its children. A child tells its parent about things by emitting signals.
- Don't reach across the tree with `get_node("../../Something")`. If a module needs something from another module, let the scene that owns both connect them.
- Use autoloads (singletons) only for things that really are global, like settings.

## Script layout

Try to keep the order from the official style guide:

1. `class_name`, `extends`, doc comment
2. signals
3. enums, constants
4. `@export` variables, then other public variables, then private ones
5. `@onready` variables
6. `_init`, `_ready`, other built-in callbacks (`_process`, `_input`, ...)
7. public methods, then private methods

## Comments

- Write a doc comment (`##`) on every `class_name` script and on public methods whose purpose isn't obvious.
- Comments explain *why*, not *what*.
