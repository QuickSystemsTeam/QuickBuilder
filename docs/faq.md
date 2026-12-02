# FAQ and limits

## What QuickBuilder leaves to your game

**Does it have gold, wood, a shop or in-app purchases?** No: QuickBuilder has no economy. Your game keeps its own
resources and charges for buildings and upgrades through the Rules (see [Blueprint hooks](hooks.md)). The guide shows a
shop that sells a building and lets the player place it at once.

**Does it have builders, workers or production?** No. Limit how many buildings build at once in your Rules (see *Only
so many builders* in the guide's Rules page); production timers are yours, for example on buildings tagged
State.Producing.

**Battles, troops, AI or pathfinding?** No: QuickBuilder builds bases. Your game decides what happens in them.

**Does it save my game?** Players' layout slots are kept in a save game on their machine by default (switch it off to
keep them on your server). The rest is yours: QuickBuilder gives you the whole base as data or JSON text (Get Layout,
Layout To Json) for your own save system.

**Is it multiplayer?** No: QuickBuilder does not replicate over a network. Layouts are plain data, ready for your own
backend (visiting a friend's base, a server that keeps layouts).

**Can players build off the grid, stack or build several storeys?** No: buildings sit on whole tiles of a flat grid
and rotate in 90 degree steps.

**Will it change my level or my assets?** No. QuickBuilder changes only what it spawns, and only while playing. Keep
Layout, Save Layout As Asset, Bake Fitted Mesh and Create Building are buttons you press, and make new assets or change
QuickBuilder's own Base.

## Limits

- Grids are flat, made of square tiles. Buildings sit on whole tiles and rotate in 90 degree steps.
- Single player: no replication.
- Buildings show static meshes; your own Building Actor class can add anything else (moving parts, effects).
- Joining pieces (walls, fences, paths) are 1 x 1 and join along the grid's four sides, not diagonally.
- The largest base tested is 300 x 300 tiles with 30,000 pieces on PC (see [Performance](performance.md)).
- Platforms: Windows and Android, each tested on real hardware. Engines 5.3 to 5.8.

## Questions

**My building has no picture in the build menu.** In the full version its icon is made from its mesh as soon as the
first level has one; if Icon is empty, press **Generate Icon** under it. See *Icons* in the guide's Buildings page.

**Can obstacles be scattered at random?** Not by QuickBuilder: obstacles are buildings with Is Obstacle on, placed
where you put them in the Base's Starting Layout (see *Obstacles* in the guide's Base page). For random rocks and trees, pick tiles in your
game at play start and call the Base's **Place Building** for each; **Is Area Free** tells you first whether one fits
there, and Place Building simply returns false where it doesn't.

**My building is the wrong size or floats.** Its Fit settings put any mesh on its tiles: see *Your own meshes* in the
guide's Buildings page. Model to the recommended sizes and it needs no fitting at all.

**There is a grey sphere in my level when I play.** That is Unreal's default pawn, from your game mode, not
QuickBuilder. QuickBuilder needs no pawn: use your own character, or a game mode whose Default Pawn Class is None
(the demo level does this).

**The build menu says an entry can't be built.** It has none left at this Base Level. Choosing it says why; your
Rules' Get Unavailable Reason can say your own reason.

**How do I get help?** Write to [quicksystemssupport@gmail.com](mailto:quicksystemssupport@gmail.com) with your engine
version and what you tried.
