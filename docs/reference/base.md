# QuickBuilder Base

The actor that is one base: its grid, its buildings and how players build there.

## Settings

| Of | Category | Setting | What it does | Default |
|---|---|---|---|---|
| Base | QuickBuilder > Grid | Grid Size | How many tiles across and deep. | 20 x 20 |
| Base | QuickBuilder > Grid | Tile Size | How wide one tile is. Buildings are measured in tiles, so this sets the scale of everything. | 200f |
| Base | QuickBuilder > Grid | Ground | Generated makes its own grass. None builds on your level's floor. | Generated |
| Base | QuickBuilder > Grid | Ground Border *(advanced)* | How many tiles of ground reach past the grid. | 2 |
| Base | QuickBuilder > Grid | Ground Material *(advanced)* | The ground's material. Empty uses QuickBuilder's grass. |  |
| Base | QuickBuilder > Grid | Blocked Areas | Tiles nobody can build on, like a river or a road. |  |
| Base | QuickBuilder > Grid | Blocked Area Color *(advanced)* | The shade over blocked tiles. Alpha sets how strong it is. | colour (0.02, 0.02, 0.03, 0.9) |
| Base | QuickBuilder > Grid | Show Grid Outside Build Mode | Show the grid when not building. Players can switch it with the Grid button. | off |
| Base | QuickBuilder > Grid | Show Tile Numbers *(advanced)* | Number the tiles along two edges while the grid shows. | on |
| Base | QuickBuilder > Buildings | Catalog | The buildings players can place here. |  |
| Base | QuickBuilder > Buildings | Starting Layout | Buildings already here when play starts, like a town hall or rocks to clear. |  |
| Base | QuickBuilder > Buildings | Build Limits | Level progression: how many of each building players may build at each Base Level. Empty: as many as they like. |  |
| Base | QuickBuilder > Buildings | Base Level | The Base Level players start at (1 is the Build Limits' first). Your game moves it on with Set Base Level. | 1 |
| Base | QuickBuilder > Buildings | Remove To Storage | Remove puts a building into Storage: the player keeps it, with its level and tags, and puts it back from the build menu. Off: Remove demolishes it (On Building Removed, to refund it). Obstacles are always cleared. | on |
| Base | QuickBuilder > Layouts | Loadout Slots | How many layout slots players get in the Layouts panel. | 3 |
| Base | QuickBuilder > Layouts | Save Loadouts Locally *(advanced)* | Players' saved layouts are kept on their machine, in a save game. Off: your game stores them itself (On Loadout Saved, Set Loadout Json). | on |
| Base | QuickBuilder > Layouts | Loadout Save Slot *(advanced)* | The save game slot name players' layouts are kept under on their machine. Give each base its own. | QuickBuilderLayouts |
| Base | QuickBuilder > Buildings | Starting Layout Asset | Buildings kept in a Layout asset, placed at play start instead of Starting Layout when set. |  |
| Base | QuickBuilder > Rules | Rules Class | Your game's say on what can be built or removed, like costs and limits. The default allows everything. |  |
| Base | QuickBuilder > Camera | Camera Mode | When players see through the build camera: only in build mode, from the start, or never. | Build Mode Only |
| Base | QuickBuilder > Camera | Camera Profile | How the build camera looks and moves. Pick a preset or make your own. |  |
| Base | QuickBuilder > Look and Feel | UI Style | The font, colours, sizes and icons of all the buttons and menus. |  |
| Base | QuickBuilder > Widgets | Catalog Widget Class *(advanced)* | The build menu. |  |
| Base | QuickBuilder > Widgets | Build Button Widget Class *(advanced)* | The buttons in the corner. Clear it to use only keys or your own buttons. |  |
| Base | QuickBuilder > Widgets | Controls Widget Class *(advanced)* | The Controls panel. |  |
| Base | QuickBuilder > Widgets | Selected Panel Widget Class *(advanced)* | The buttons by a selected building. |  |
| Base | QuickBuilder > Widgets | Hold Ring Widget Class *(advanced)* | The buttons under a lifted building. |  |
| Base | QuickBuilder > Widgets | Confirm Widget Class *(advanced)* | Place and Cancel, when placing must be confirmed. |  |
| Base | QuickBuilder > Widgets | Info Widget Class *(advanced)* | The screen the Info button opens: the built-in Info panel (name, level, description), or your own subclass. Empty: the description shows as a line in the selected building's buttons instead. |  |
| Base | QuickBuilder > Widgets | Reticle Widget Class *(advanced)* | The aiming ring in the middle of the screen with a gamepad. Clear it for none. |  |
| Base | QuickBuilder > Widgets | Highlight Widget Class *(advanced)* | The outline round the button the d-pad picks. |  |
| Base | QuickBuilder > Widgets | Hold Progress Widget Class *(advanced)* | The ring that fills while holding a building. Clear it for none. |  |
| Base | QuickBuilder > Widgets | Confirm Dialog Widget Class *(advanced)* | Yes-or-no questions (Remove All, saving and loading layouts). |  |
| Base | QuickBuilder > Widgets | Loadouts Widget Class *(advanced)* | The players' layout slots (the corner Layouts button). Clear it for none. |  |
| Base | QuickBuilder > Widgets | Upgrade Confirm Widget Class *(advanced)* | Asks before an upgrade starts. |  |
| Base | QuickBuilder > Widgets | Upgrade Bar Widget Class *(advanced)* | The timer over an upgrading building. Clear it for none. |  |
| Base | QuickBuilder > Look and Feel | Feel | How building feels: lifting, carrying, landing, effects, rumble and sounds. |  |
| Base | QuickBuilder > Buildings | Confirm Upgrades | Players confirm an upgrade before it starts (what it costs, how long it takes); off, it starts on the press. | on |
| Base | QuickBuilder > Buildings | Confirm Placement: Mouse *(advanced)* | With a mouse, a building waits for Place before it's built. | off |
| Base | QuickBuilder > Buildings | Confirm Placement: Gamepad *(advanced)* | With a gamepad, a building waits for Place before it's built. | off |
| Base | QuickBuilder > Buildings | Confirm Placement: Touch *(advanced)* | With touch, a new building is put down in the middle of the screen with its Confirm buttons: drag it with a finger (or tap where it should go), then Place builds it. Off: it is built where the finger lifts. | on |
| Base | QuickBuilder > Look and Feel | Scaffold Pole Mesh *(advanced)* | Scaffolding is built from three parts round a building of any size while it upgrades or is being built (a building's own Under Construction Mesh shows instead when it has one). The pole: one metre along Z from its foot. |  |
| Base | QuickBuilder > Look and Feel | Scaffold Plank Mesh *(advanced)* | The scaffolding's walkway plank: one metre along X from its centre. |  |
| Base | QuickBuilder > Look and Feel | Scaffold Brace Mesh *(advanced)* | The scaffolding's cross brace: one metre along X from its centre. |  |
| Base | QuickBuilder > Look and Feel | Sound Effects | Play building sound effects. Players can switch them too, from your settings menu. | on |
| Base | QuickBuilder > Input | Toggle Mapping Context *(advanced)* | Keys that work the whole time: entering build mode. |  |
| Base | QuickBuilder > Input | Build Mapping Context *(advanced)* | Keys that work only in build mode. |  |
| Base | QuickBuilder > Input | Camera Mapping Context *(advanced)* | Keys that work while looking through the build camera. |  |
| Base | QuickBuilder > Input | Input Actions *(advanced)* | The actions those keys trigger. |  |
| Base | QuickBuilder > Input | Auto Add Player Component *(advanced)* | Add a QuickBuilder Player to the player controller at play start. Turn off if you add your own. | on |
| Tile Area | QuickBuilder | Tile | The area's tile with the lowest X and Y. | 0 |
| Tile Area | QuickBuilder | Size | How many tiles the area covers along X and Y. | 1 x 1 |
| Starting Building | QuickBuilder | Building | The building to place. | none |
| Starting Building | QuickBuilder | Tile | The building's tile with the lowest X and Y. | 0 |
| Starting Building | QuickBuilder | Rotation | Quarter turns, 0 to 3. | 0 |
| Starting Building | QuickBuilder | Level | The level it starts at, from 0 (the building's first Level). | 0 |

## Blueprint functions

| Of | Function | Kind | What it does |
|---|---|---|---|
| Base | Tile To World(Tile) | Pure | World location of a tile's centre, on the ground's surface. |
| Base | World To Tile(World Location) | Pure | The tile under a world location (it may be outside the grid; check with Is Tile Inside). |
| Base | Is Tile Inside(Tile) | Pure | True if a tile is on the grid. |
| Base | Intersect Surface(Ray Origin, Ray Direction, Out World Location) | Pure | Where a ray (for example from the mouse cursor) meets the base's surface, in world space. False if the ray points away from the surface. |
| Base | Get Footprint Tiles(Building, Tile, Rotation) | Pure | Every tile a building would cover with its origin tile at Tile and the given quarter turns. |
| Base | Is Area Free(Building, Tile, Rotation) | Pure | True if every tile the building would cover is on the grid, not blocked and free. |
| Base | Is Tile Blocked(Tile) | Pure | True if the tile is inside one of the Blocked Areas. |
| Base | Can Player Place(Building, Tile, Rotation) | Pure | True if a player may place the building here: the area is free and the Rules allow it. |
| Base | Can Player Remove(Building) | Pure | True if a player may remove this building: its Can Remove setting is on and the Rules allow it. |
| Base | Place Building(Building, Tile, Rotation, Out Placed) | Call | Places a building directly (no preview, no undo, Rules not asked). Returns false, placing nothing, if the area isn't free. |
| Base | Remove Building(Building Id) | Call | Removes a placed building directly (Rules not asked). Returns false if no building has this ID. |
| Base | Move Building(Building Id, New Tile, New Rotation) | Call | Moves or turns a placed building directly (no undo, Rules not asked). Returns false, changing nothing, if no building has this ID or it doesn't fit there. A building that can't rotate keeps its rotation. |
| Base | Can Player Move(Building, New Tile, New Rotation) | Pure | True if a player may move a building there: it can move, the area is free (its own tiles count as free) and the Rules' Can Place allows it. |
| Base | Store Building(Building Id) | Call | Takes a building off the base into Storage (no undo, Rules not asked): it stays the player's, with its ID, level, tags and any upgrade. Obstacles can't be stored. |
| Base | Place From Storage(Stored Id, Tile, Rotation, Out Placed) | Call | Puts a stored building back on the base at Tile (no undo, Rules not asked), as it was. False if it isn't stored or doesn't fit there. |
| Base | Get Stored Buildings() | Pure | The buildings in Storage. |
| Base | Count Stored(Building) | Pure | How many of a building are in Storage. |
| Base | Get Next Stored(Building) | Pure | The stored building of this kind that is put down next (the highest level first), or an invalid ID. |
| Base | Move Buildings Together(New Spots, false) | Call | Moves several buildings at once (no undo, Rules not asked), each to the Tile and Rotation in its entry (found by Id): they may swap places or take each other's tiles. False, changing nothing, if any doesn't fit. |
| Base | Start Upgrade(Building Id) | Call | Starts upgrading a building to its next level directly (Rules not asked). Its next level's Upgrade Time runs in real time, measured by the Rules' Get Current Time; with no time it reaches the level at once. False, changing nothing, if it has no next level or is upgrading already. |
| Base | Can Player Upgrade(Building) | Call | True if a player may upgrade this building now: it has a next level, isn't upgrading, and the Rules' Can Start Upgrade allows it. |
| Base | Start Construction(Building Id) | Call | Starts a newly placed building's build: its first level's Build Time, with scaffolding and a timer like an upgrade. A player's placement does this by itself; call it after your own Place Building if yours should take time too. False, changing nothing, if its first level has no Build Time or it is on a timer already. |
| Base | Finish Upgrade Now(Building Id) | Call | Finishes an upgrade, or a new building's build, at once (Rules not asked). False if it is neither. |
| Base | Cancel Upgrade(Building Id) | Call | Stops an upgrade: the building stays at its level and On Upgrade Cancelled fires (refund there). A new building's build stopped this way comes down (On Upgrade Cancelled, then On Building Removed). |
| Base | Get Upgrade Progress(Building Id) | Pure | How far a building's upgrade has got, 0 to 1; 0 when it isn't upgrading. |
| Base | Get Upgrade Time Left(Building Id) | Pure | How long a building's upgrade has left; zero when it isn't upgrading. |
| Base | Set Building Level(Building Id, Level) | Call | Sets a building's level directly, with no upgrade (an upgrade in progress is dropped). Fires On Building Level Changed. False if the level doesn't exist. |
| Base | Add Building Tag(Building Id, Tag) | Call | Adds one of your game's Gameplay Tags to a building (State.Damaged, say). Saved with it; fires On Building Tags Changed when it changes something. False if there is no such building. |
| Base | Remove Building Tag(Building Id, Tag) | Call | Takes a Gameplay Tag off a building. |
| Base | Set Building Tags(Building Id, New Tags) | Call | Replaces all of a building's Gameplay Tags. |
| Base | Building Has Tag(Building Id, Tag) | Pure | True if the building has the tag (or one under it: State.Damaged counts as State). |
| Base | Get Buildings With Tag(Tag) | Pure | Every building with the tag (or one under it), such as all State.Producing buildings to collect from. |
| Base | Get Current Time() | Pure | The time upgrades are measured by: the Rules' Get Current Time. |
| Base | Get Line(Building Id) | Pure | A joining piece's row: the pieces in line with it, joined end to end at the same level, straight through junctions and crossings, up to and including the next corner or end each way (the piece itself first). For a corner, junction or crossing piece, the longer row through it. Other buildings: just themselves. |
| Base | Update Upgrades() | Call | Finishes every upgrade whose time has run out (done by itself several times a second; call it after changing the clock your Rules report). |
| Base | Is Any Upgrading() | Pure | True while any building on this base upgrades. |
| Base | Set Base Level(New Base Level) | Call | Moves players to another Base Level, from 1 (your game decides when: a town hall upgrade, a quest, an XP level). |
| Base | Get Base Level() | Pure | The Base Level players are at, from 1. |
| Base | Add Extra Buildings(Building, Count) | Call | Allows Count more of a building on top of the Base Level's number (negative takes some away), for rewards and purchases. Kept for this play session: save it with your game (Get Extra Buildings). |
| Base | Get Extra Buildings(Building) | Pure | How many extra of a building Add Extra Buildings has allowed, to save with your game. |
| Base | Get Building Limit(Building) | Pure | How many of a building may stand on the base now (its Base Level's number plus extras), or -1 for no limit. |
| Base | Count Placed(Building) | Pure | How many of a building stand on the base. |
| Base | Count Owned(Building) | Pure | How many of a building the player owns: on the base and in Storage. |
| Base | Get Buildings Left(Building) | Pure | How many more of a building may be built (the limit minus those standing), or -1 for no limit. The Rules' Get Available Count returns this unless you override it. |
| Base | Is Building Locked(Building) | Pure | True while the stage allows none of the building yet (it shows greyed in the build menu, with the stage that unlocks it). |
| Base | Get Loadout Json(Slot Index) | Pure | A slot's saved layout as JSON text; empty for an empty slot. |
| Base | Set Loadout Json(Slot Index, Json) | Call | Fills a slot (from your own storage, or to clear it with empty text); saved to the player's machine when Save Loadouts Locally is on. |
| Base | Get Loadout Building Count(Slot Index) | Pure | How many buildings a slot holds; -1 for an empty slot. |
| Base | Apply Loadout(Layout, Out Skipped) | Call | Arranges the player's own buildings as a saved layout (Rules not asked), like Clash of Clans' layouts: each saved spot takes one of the player's buildings of that kind, on the base or in Storage (the same one if it still exists), which keeps its current level, tags and upgrade. Buildings the layout has no place for, or whose spot is now taken by something that stays (an obstacle, a building that can't move, a blocked area), go into Storage. Nothing is created or lost. OutSkipped names the saved spots left empty. |
| Base | Get Layout() | Pure | Everything on this base, to save or copy. |
| Base | Load Layout(Layout, Out Skipped) | Call | Replaces everything on this base with a layout (Rules not asked, no undo): every building with its ID, level, state and upgrade. Buildings that don't fit (the grid changed since) are left out and counted in OutSkipped. Upgrades whose time ran out while the layout was stored finish at once. |
| Base | Layout To Json(Layout) | Pure | A layout as JSON text, to store anywhere (a save file, your server). |
| Base | Layout From Json(Json, Out Layout, Out Error) | Call | Reads a layout from JSON text. False, with the reason in OutError, for text that isn't a layout or a layout from a newer QuickBuilder. Older layouts are upgraded. Buildings this game no longer has are left out (OutError names them; the rest loads). |
| Base | Get Rules() | Pure | The rules in use, made from Rules Class. |
| Base | Set Catalog(New Catalog) | Call | Swaps the build menu's buildings, for example when the player reaches a new era. An open build menu updates. |
| Base | Get Building At(Tile, Out Placed) | Pure | The building covering a tile. False if the tile is empty. |
| Base | Get Placed Buildings() | Pure | Every building on this base. |
| Base | Get Building(Building Id, Out Placed) | Pure | The placed building with this ID. False if there is none. |
| Base | Get Building Actor(Building Id) | Pure | The actor showing a placed building, or none. |
| Base | Get Batched Count() | Pure | How many copies are drawn in batches now (each centre and arm counts once), after the next frame's update. |

## Events

| Of | Event | When |
|---|---|---|
| Base | On Building Placed | A building was placed on this base. |
| Base | On Building Removed | A building was removed from this base. |
| Base | On Building Moved | A building was moved or rotated on this base. |
| Base | On Building Stored | A building was taken off the base into Storage (Remove, Remove All, a layout that has no place for it). The player still owns it, with its level: not a refund. |
| Base | On Building Taken From Storage | A stored building was put back on the base, as it was: not a new building, so don't charge for it. |
| Base | On Upgrade Started | A building started upgrading to its next level. |
| Base | On Upgrade Finished | A building reached its next level (its time ran out, or it was finished now). Also fired for an upgrade that takes no time, straight after On Upgrade Started. |
| Base | On Upgrade Cancelled | A building's upgrade was cancelled: refund what it cost here. Also fired when a new building's build is cancelled (its Under Construction is true), just before it comes down. |
| Base | On Construction Finished | A newly placed building finished being built (its first level's Build Time ran out, or it was finished now). |
| Base | On Building Level Changed | A building's level changed, by an upgrade or by Set Building Level. |
| Base | On Loadout Saved | A player saved a layout to a slot: Json is what it holds (store it yourself if Save Loadouts Locally is off). |
| Base | On Build Limits Changed | The Build Limits stage or the extra allowances changed: how many of each building may be built is new. |
| Base | On Building Tags Changed | A building's Gameplay Tags changed (Add, Remove or Set Building Tags). |
