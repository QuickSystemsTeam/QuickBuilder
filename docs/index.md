# QuickBuilder

QuickBuilder gives any Unreal Engine project base-building: a grid on the ground, a build menu, and buildings that
players place, rotate and remove. Drop one actor into a level and press Play; nothing in your game mode, player
controller or pawn needs to change. Everything your game decides (costs, limits, what can be cleared) plugs in
through one Rules object and a few events, so QuickBuilder works for any kind of game.

Features marked *(full version)* are not in QuickBuilder Lite.

![The demo village from the isometric camera: the Village Hall, cottages, the windmill, paths, a wall and the pond](images/camera-isometric.jpg)

## What it does

- **Grid.** Drag a QuickBuilder Base into a level: a grid of tiles, any size, with blocked areas and obstacles (rocks,
  trees) players can clear.
- **Building.** Players place, move, rotate and remove buildings from a build menu, with undo and redo.
- **Walls and paths.** Players drag them out in lines and they join up with their neighbours.
- **Upgrades and build times.** Each building can have levels, each with its own mesh and a build time that keeps
  counting while the game is closed.
- **Base Levels.** Limit how many of each building players may build, and unlock more as one building (like a town
  hall) is upgraded.
- **Layouts.** Players save their base to slots and load it back.
- **Build camera.** Pan, zoom and rotate around the base, with four presets, or use your own camera.
- **Controls.** Mouse and keyboard, gamepad and touch.
- **Look.** Change fonts, colours and icons in one asset, or replace any widget with your own.
- **Your game's rules.** Costs, limits and saving are yours: QuickBuilder asks your Rules object and tells you what
  happened through events.

## Where to start

1. [Tutorial](tutorial.md): your first base in five minutes, and the demo village.
2. [User Guide](guide/the-base.md): every feature, one page each.
3. [Blueprint hooks](hooks.md): how your game plugs in, with worked examples.
4. [Reference](reference/base.md): every setting and Blueprint function, from the plugin itself.

QuickBuilder supports Unreal Engine 5.3 to 5.8, on Windows and Android. Questions and bug reports:
[quicksystemssupport@gmail.com](mailto:quicksystemssupport@gmail.com).
