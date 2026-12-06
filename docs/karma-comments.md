# Karma comment drafts (r/godot)

Edit each in your own words before posting. Only post what you'd actually say.

## 1. Automatic instance of autoloaded class?
https://www.reddit.com/r/godot/comments/1xdkmp6/

autoloads get instantiated by the engine on startup, so that blank `Vector.new()` call is the autoload itself being created with no arguments. that's by design, it's what makes it a singleton.

if you want to create your own instances with `Vector.new(1, 2, 3)`, take it out of project settings > globals > autoload and keep just the `class_name`. the class is available everywhere without being autoloaded. if you also need a singleton, make that a separate script. (and if the autoload name matches the class_name, godot warns that the class hides an autoload singleton.)

## 2. Learning Godot from scratch
https://www.reddit.com/r/godot/comments/1xdj982/

brackeys is a good place to start. his godot 4 series gets you moving quickly and doesn't assume much. once you're through it, do the official "your first 2d game" tutorial in the docs as well. the docs are unusually good and teach the node, scene and signal way of thinking that tutorials often skip.

the thing that helped me most was finishing something small instead of hopping between tutorials. entering a short game jam is a good way to force that.

## 3. Added some defeat messages to my game
https://www.reddit.com/r/godot/comments/1xdj7ot/

what kind of game is it? the tone matters. a few that work in most games: "task failed successfully.", "that one was on you.", "have you tried not dying?", "respawning... eventually."

short and a little self-aware lands best. mixing in a few rare ones also keeps repeat deaths funny instead of repetitive.

## 4. I want to add death effects to the Brackey's tutorial game
https://www.reddit.com/r/godot/comments/1xcy2vn/

the existing answers cover a ui overlay and a death manager node, but nobody has answered the "i shouldn't reference the camera from the killzone" part, and signals are the usual answer to that.

draft:

the "don't reference nodes elsewhere in the tree" worry is exactly what signals are for. rule of thumb: call down, signal up. the killzone shouldn't know the camera exists. it just announces that something happened, and whatever cares listens.

so the killzone (or the player) declares `signal died` and emits it when the player dies. the camera script, the death overlay and a sound player each connect to it and do their own thing. the killzone never mentions any of them, and you can add or remove effects without touching it.

the same trick covers your screen shake on hit. the player emits `hit`, and the camera connects to it and shakes itself. if they're too far apart in the tree to connect easily, a tiny autoload that only declares signals (an "events" bus) works too, but try connecting directly first.

## 5. Explosions does not feel right and player slows down after explosion
https://www.reddit.com/r/godot/comments/1xcor2x/

0 comments when i checked, 24 hours old. i couldn't see the code screenshot, so the draft is based on their description. read their code and edit before posting.

draft:

i can't see the code, so going off your description. the slowdown is the easier one.

`move_toward(velocity.x, direction * SPEED, accel)` always pulls velocity toward `direction * SPEED`. after an explosion your speed is above SPEED, so pressing the same direction pulls you down to SPEED. fix: only accelerate when you're under the max speed, or when the input opposes your movement:

```
if abs(velocity.x) < SPEED or sign(direction) != sign(velocity.x):
    velocity.x = move_toward(velocity.x, direction * SPEED, accel)
```

some games also use a much smaller acceleration while in the air so the launch feels floaty instead of snapping back.

for diagonal shots feeling too vertical, print the launch direction at the moment of the explosion. if you compute it as `(player.global_position - explosion_position).normalized()`, an explosion that lands on the floor below you gives a mostly upward vector even when you aimed diagonally. also check whether you set `velocity = dir * force` or add to it, because setting it replaces the horizontal speed you already had. gravity then also eats vertical impulse right away, so tuning the force per axis can help it feel right.

## Skipped
- https://www.reddit.com/r/godot/comments/1xdcxxf/ (data/node between scenes): already answered well. persistent player outside the level, a resource held by an autoload, and a persistent main scene are all in the comments.

## Other places to find real karma
- r/playmygame: play someone's game for a few minutes and give specific feedback.
- r/godot "help me" threads with 0 comments: only answer what you know.
