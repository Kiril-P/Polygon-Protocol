# r/godot quick-answer cheat sheet

what worked on the autoload thread: a fresh "help me" post with 0 comments, a question with one certain answer, answered early. these are the questions that come up over and over. when a new thread matches, adapt the draft to what they actually wrote (mention their node or variable names) and post it in your own words. never paste one in without reading the thread.

how to find them: open https://www.reddit.com/r/godot/new/ and look for the "help me" flair with 0 comments. ask me to re-run the search any time and i'll list the fresh ones.

---

## 1. null instance / "invalid access to property" on a node
**spot it:** error mentions `null instance` or `Node not found`, usually with `@onready var x = $Something`.

the usual causes are a node path that doesn't match the scene tree (it's case-sensitive and the path is relative to the script's node), or the code running before the node exists. `@onready` only runs when the node is ready, so don't read that variable in `_init()`. check that the node is actually a child of the node the script is on, or mark the node as a unique name (right-click > "access as unique name") and use `%Name` so renaming or moving it doesn't break the path. paste the error and your scene tree if it's still failing.

## 2. Area2D `body_entered` never fires
**spot it:** "my signal doesn't trigger when the player touches the area".

check these in order: (1) the area has a CollisionShape2D with a shape assigned, (2) the player's collision *layer* is included in the area's collision *mask*, (3) `monitoring` is on, (4) the signal is actually connected (the green icon in the node's Signals tab), (5) the player is a physics body (CharacterBody2D, StaticBody2D or RigidBody2D). `body_entered` only detects bodies. area-to-area uses `area_entered`.

## 3. pixel art looks blurry
**spot it:** "my sprites are blurry / blurred when scaled".

Project Settings > Rendering > Textures > Default Texture Filter > set it to **Nearest**. for crisp scaling also set Display > Window > Stretch Mode to `canvas_items` (or `viewport` for a fixed low resolution) and scale mode to `integer`.

## 4. tween restarting every frame
**spot it:** animation stutters or loops weirdly when created inside `_process`.

`create_tween()` makes a brand new tween each call, so doing it every frame stacks hundreds. keep a variable for the tween and only create it when the state changes (e.g. when you start moving), and `kill()` the old one when you stop.

## 5. `is_action_pressed` fires every frame
**spot it:** "my jump / shoot triggers many times when I press the key once".

`is_action_pressed` is true for every frame the key is held. use `is_action_just_pressed` for a one-shot press, or handle it in `_unhandled_input(event)` where each press arrives once.

## 6. character moves too fast, or at a different speed on different machines
**spot it:** movement speed varies, or they multiply by `delta` inside `move_and_slide`.

`move_and_slide()` already applies delta internally, so `velocity` should be in pixels per second and you should not multiply it by `delta` again. for anything you move by hand with `position += ...` in `_process`, do multiply by `delta`.

## 7. crash or skipped items when removing things in a loop
**spot it:** `queue_free()` or `erase()` inside a `for` loop.

removing from an array while looping over it skips items. loop over a copy (`for e in enemies.duplicate():`) or loop backwards. `queue_free()` doesn't remove the node until the end of the frame, so it can still be touched afterwards. check `is_instance_valid(node)` before using something that may have been freed.

## 8. Godot 4 signal and await syntax
**spot it:** old Godot 3 code like `connect("pressed", self, "_on_pressed")` or `yield(...)`.

in Godot 4 it's `button.pressed.connect(_on_pressed)`, and a timer wait is `await get_tree().create_timer(1.0).timeout`. `yield` is gone, replaced by `await`.

## 9. save file works in the editor but not in the exported game
**spot it:** saving to `res://`.

`res://` is read-only in an exported game. save to `user://` instead (e.g. `FileAccess.open("user://save.json", FileAccess.WRITE)`). it resolves to a per-user folder on desktop and to browser storage on the web export.

## 10. web export black screen or won't run
**spot it:** "exported to HTML5 and it doesn't load" or `SharedArrayBuffer` errors.

web exports with thread support need special cross-origin headers that a lot of hosts don't send. in the export preset, turn thread support off for a single-thread build (available in recent 4.x versions) and it runs on plain static hosting like itch.io. also serve it over HTTP(S), not by opening the html file directly.

## 11. UI button won't click
**spot it:** a Control or Button ignores the mouse.

another Control is probably sitting on top and eating the click. every Control has `mouse_filter` set to Stop by default. set full-screen overlays and decorative panels to **Ignore** (or Pass). you can also click the node in the Remote tab while the game runs to see what's under the mouse.

## 12. make a sprite face the mouse
**spot it:** "how do I rotate toward the cursor".

`look_at(get_global_mouse_position())` in `_process`. it points the node's +X axis at the target, so draw the sprite facing right, or add `rotation += PI/2` if it faces up.

## 13. jittery movement with physics bodies
**spot it:** a CharacterBody or RigidBody shakes or stutters.

do movement in `_physics_process`, not `_process`. if it's the camera that stutters, try the Camera2D position smoothing, or follow the body from `_physics_process` too.

---

## rules for yourself
- answer only what you've seen or can check. say "i think" when you're not sure.
- ask for the error message or a screenshot of the scene tree when the question is vague. that counts as a helpful comment.
- other answers in some r/godot threads already look generic and written in the same polished style. replies in your own plain words will read as more human and get more upvotes.
- don't comment in 20 threads in an hour. a few good comments a day is safer.
- rule 1 on r/godot is "english only, please". rule 3 is "use appropriate flairs".
