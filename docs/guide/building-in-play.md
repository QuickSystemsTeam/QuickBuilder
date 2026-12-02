# Building in play


| Action | Mouse and keyboard | Gamepad *(full version)* |
|---|---|---|
| Enter or leave build mode | B, or the Build / Done button | Top face button (Y) |
| Pick a building | Click it in the build menu, or drag it onto the grid | X goes into the build menu (X or B back out); the d-pad picks a building, A takes it |
| Rotate the building | R | Shoulders (RB, LB) |
| Place it | Left-click (only on green tiles) | It goes under the middle of the screen as the left stick moves the view; the d-pad moves it a tile at a time (the camera stays). Its Place (A) and Cancel (B) show under it; Place greys out where it can't go |
| Put it back | Right-click or Esc | Right face button (B) |
| Select a building | Click it (its Move, Rotate and Remove buttons appear; *full version:* Info and your own buttons too) | Aim the ring at it (the building glows and its name shows) and press A |
| Move the selected building | Its Move button | A again (its Move button is picked for you) |
| Use the selected building's buttons | Click them | The d-pad steps through its buttons only (right or down for the next, left or up back, round and round); A presses the picked one; B is Done |
| Lift and move it *(full version)* | Hold the left button on it until it lifts, then let go: it follows the cursor. Click to put it down, right-click or Esc to put it back | Hold A on it; it stays in hand: move it, A places, B cancels |
| Undo, redo *(full version)* | Ctrl+Z, Ctrl+Y (or Ctrl+Shift+Z), or Undo / Redo in the build menu | Undo / Redo in the build menu (d-pad, A) |
| Remove buildings | Remove in the build menu, then click a building; right-click or Esc stops removing | Remove in the build menu (X, d-pad, A), then A on a building; B stops |
| Any on-screen button *(full version)* | Click it | In whatever is open (the build menu after X, a selected building, Info), the d-pad picks it and A presses it |
| Leave build mode another way | Esc when not placing or removing. A right-click never leaves build mode, so a stray click can't throw you out | B when not placing or removing |
| Pan the build camera | W A S D or the arrow keys; drag with the middle mouse button, or drag empty ground with the left button | Left stick |
| Zoom | Mouse wheel (towards the cursor) | Triggers |
| Rotate the camera *(full version)* | Q and E | Right stick |
| Show or hide the grid | The Grid button, in or out of build mode | |
| Back to the start view | Home, or the Recenter button | Press the right stick |
| See every control | The Controls button in build mode | |

QuickBuilder switches between mouse and gamepad by itself, following whichever the player touched last, and works
fully with either alone. With a gamepad the mouse cursor hides, an aiming ring sits in the middle of the screen (the
camera pans under it) and the building under it glows, and every button shows the gamepad button that does it in its
corner. The d-pad works only in what is open, one thing at a time: the build menu (only X goes into it; moving the
left stick leaves it), a selected building's buttons, or an Info screen. The picked button grows, wears a thick
outline and carries the A badge, so it is always plain what A will do; a selected building also shows **B Done**
under its name. The ring hides while a building is selected, and the left stick then only looks around. A building
in hand sits under the middle of the screen (picked up, the view glides to it first); the d-pad nudges it a tile at a
time without moving the view, and the next stick move brings it back under the middle, so every tile the view
reaches, the building reaches. The hidden mouse cursor is parked in the screen's corner, so moving the view never
lights up a button under it.

Whatever is in hand says what can be done with it: with a gamepad its buttons show under it; with the mouse (whose
cursor the buttons would only run away from) a hint line does, read from your key bindings: the mouse buttons as
pictures and other keys on key caps, each with one word ("Place", "Rotate", "Cancel"; for a wall, the drag picture
and "Build"). Off the grid no tile is marked.

All default keys and buttons are in three input mapping assets (Plugins > QuickBuilder > Input: IMC_QB_Toggle,
IMC_QB_Build, IMC_QB_Camera). To change them, duplicate those, edit your copies and set them on the Base (Input,
advanced). The Controls panel and the button hints read whatever is set, so they always show the real keys.

Build mode's keys are active only while building, and the camera's only while the player looks through the build
camera; they take priority over your game's own keys only then, so they never get in the way of normal play. While
the build camera is in use, your pawn stays possessed but ignores move and look input, so W A S D never walks your
character around behind the build view. Swap any key for your own Input Action on the Base (Input > Input
Actions).

The **Controls** panel (Controls button, build mode) lists every control for the device in use, read from the Base's
own input mappings: keys you rebind show as they are.

![The Controls panel listing mouse and keyboard controls](../images/controls.jpg)

You can drive everything from your own UI or code with the **QuickBuilder Player** component on the player
controller: Enter Build Mode, Exit Build Mode, Toggle Build Mode, Begin Placing, Confirm Placement, Cancel
Placement, Rotate Placement, Begin Removing, Stop Removing, Remove Building At, Toggle Grid, Toggle Controls and
Reset View;
*(full version)* Select, Deselect, Begin Moving, Rotate Selected, Remove Selected, Undo and Redo.

### Editing buildings *(full version)*

![The Village Hall selected: its name and level, and Move, Rotate, Remove, Upgrade and Info above it](../images/selected.jpg)

- **Select:** click a building in build mode. Its tiles light softly and its buttons open in an arc just above it
  (below it near the top of the screen), under its name: **Move**, **Rotate**, **Remove**, **Info** (its
  Description) and a button for each of its own **Actions**. They follow the building as the view moves. Buttons
  for what it can't do are hidden. Click empty ground, right-click or press Esc to deselect.
- **Move:** Move puts the cursor on the building and picks it up by its centre; it follows the cursor, green where
  it fits (its own tiles count as free) and red where it doesn't. Click to put it down, right-click or Esc to put it
  back where it was.
- **Rotate:** rotates it a quarter turn about its centre. If it doesn't fit rotated where it stands, it is picked up
  rotated, for the player to find it a spot.
- **Lift:** press and hold a building (Feel > Hold Time, 0.35 s): a ring fills round the cursor, and as it closes
  the building lifts straight off the grid. Let go: it stays in hand and follows the cursor. Click to put it down
  (where it can't go it shakes its head and stays in hand); right-click or Esc puts it back. A hint under it names
  these clicks. With a gamepad its **Hold Ring** shows under it instead: Rotate, Remove, Cancel, and Place once it
  fits.
- **Undo and redo** cover place, move, rotate and remove for the whole build session (up to 200 steps); leaving build
  mode keeps what was built and clears the history. Your Rules' Can Place is asked, with From Undo set, before a
  building comes back, and every undo fires the normal events with **From Undo** set, so your game can refund or
  charge again.
- **Outside build mode**, a click on a building fires **On Building Tapped** (your game still gets the click too),
  for your own info panel or interaction. With Camera Mode From Start, dragging browses the base.

**Where the buttons sit** is set in the UI Style's **Building Buttons**: **Placement** (Above, Beside, or Bottom of
Screen), **Distance From Building**, **Button Spacing** and **Curve** (0 a straight line, 1 half a circle). Above
falls back to below the building, and Beside to its left, when there's no room; Bottom of Screen is always a
straight row. The hold ring's colour and size are in the UI Style (UI Buttons, advanced: Hold to Possess); whether
holding lifts a building, and how long it takes, are in the Feel (Picking Up: Hold to Possess, Hold Duration).

### Upgrades *(full version)*

A building upgrades through its **Levels**: the first is how it is placed, each one after is a level it can reach.
Each level has its own **Mesh** (and Arm Mesh for a wall) and a **Build Time** in seconds, real time that carries on
while the game is closed. 0 is at once (the demo wall); the demo windmill takes 10 seconds to reach level 2.

**Building takes time too.** The first level's Build Time is how long a *new* building takes to build after a player
places it: it stands in its scaffolding with a timer bar, Finish and Stop, just like an upgrade, and its name says
"Being built". **Stop** takes the unfinished building down (On Upgrade Cancelled tells you, for the refund); when it
is done, **On Construction Finished** fires. It can't be upgraded or removed while it builds, but it can be moved.
Undo takes it back and redo puts it back still building, on the same clock. Buildings that come back from Storage, a
layout or your Starting Layout don't build again. The demo cottage takes 5 seconds. From code: **Start
Construction** after your own Place Building.

![A new cottage being built: scaffolding round it and a timer bar with 4 seconds left](../images/being-built.jpg)

**Scaffolding** stands round a building while it upgrades, built to its size: poles round its footprint, a walkway
round each deck and cross braces, as tall as the building. It works for every footprint with nothing to set up. To
change its look, set the Base's three part meshes (Look and Feel, advanced: Scaffold Pole, Plank and Brace Mesh; each
one metre long). For a building that needs its own, set its **Under Construction Mesh**: that shows instead. Turn
off its **Show Construction** for nothing at all round it.

**One mesh, a different look per level.** A level's **Materials** (advanced) replace the mesh's own, slot by slot
(leave an entry empty to keep that slot's): the same hall in stone at level 2, a new colour at level 3. No duplicate
meshes, and batched buildings show them too. A level that sets neither its own Mesh nor Materials looks like the level
before it. For a change of shape, give the level its own Mesh.

![The upgrade question: "Upgrade Village Hall? Level 1 to level 2, takes 10s" with Cancel and Upgrade](../images/upgrade-question.jpg)

![The Village Hall upgrading in its scaffolding, a timer bar under it, and Finish and Stop above it](../images/upgrading.jpg)

In play, a selected building with a next level shows **Upgrade**. Pressing it asks first: a panel names the building,
the levels and the time, with a cost line from your Rules' **Get Upgrade Label** ("500 gold"; empty shows none).
Switch the question off with the Base's **Confirm Upgrades** (UI); change its words and where it sits as described
in [Questions: their words and place](../guide/restyling-the-build-ui.md#questions-their-words-and-place-full-version). While it builds, a timer bar sits under it (in and
out of build mode) and its buttons become **Finish** and **Stop**. Its name shows its level ("Windmill · Level 2"),
and so does its Info screen. A building can't be removed while it upgrades (stop it first); it can still be moved.

For a wall, fence or road, **Row (n)** upgrades its whole straight line at once: the pieces in line with the
selected one, joined end to end and at its level, straight through junctions and crossings, up to and including the
next corner or the wall's end each way. Pointing at Row (or while its question is open) pulses the row's tiles, so
you see exactly which pieces it takes.
Your Rules are asked for each piece in turn, so the money can run out part way along.

Your game decides the cost through the Rules (Can Start Upgrade, Can Finish Upgrade Now) and refunds a stopped
upgrade in **On Upgrade Cancelled**. Timers are measured by the Rules' **Get Current Time**: the device's clock by
default, or your server's time so players can't wind their clock forward. From code: Start Upgrade, Finish Upgrade
Now, Cancel Upgrade, Get Upgrade Progress, Get Upgrade Time Left, Set Building Level, Get Line and Update Upgrades on
the Base.

**Tags:** give buildings your game's own states with Gameplay Tags, as many at once as you need (Damaged and
Producing together, say). **Add Building Tag**, **Remove Building Tag** and **Set Building Tags** change them;
**Building Has Tag** and **Get Buildings With Tag** ask. Tags are saved with the building (in layouts too) and fire
**On Building Tags Changed** on the Base and **On Tags Changed** on its actor. Some ideas:

- smoke on a building while it has *State.Damaged*, cleared when your game repairs it;
- a resource timer that runs only on buildings with *State.Producing*;
- *Boost.Speed* on buildings a power-up touched, checked in your Rules' Get Current Time to speed their upgrades;
- an achievement when Get Buildings With Tag (*Style.Stone*) reaches 50.

### Layouts *(full version)*

**Storage: nothing a player owns is lost.** Buildings taken off the base go into **Storage**, keeping their ID,
level, tags and any upgrade (which carries on and finishes there). **Remove** stores a building (the Base's **Remove
To Storage**; switch it off to demolish instead, firing On Building Removed for a refund; obstacles are always
cleared). The build menu counts stored ones in its entry's number and puts one down first, as it was, when the
player takes that entry. Stored buildings count as owned for the Build Limits. Storage is saved with the layout. Your
game hears **On Building Stored** and **On Building Taken From Storage**, not Placed and Removed: no charge, no
refund. From code: Store Building, Place From Storage, Get Stored Buildings, Count Stored, Count Owned.

![The Layouts panel: three slots, each with Save and Load](../images/layouts.jpg)

**Players' layouts.** In build mode the corner **Layouts** button opens the layout slots (3 by default: the Base's
**Loadout Slots**). **Save** keeps the base as it is in a slot (asking before it writes over one). **Load** asks first
("your current layout will be replaced"), then arranges the player's own buildings as saved, as mobile base-builders
do:

- each saved spot takes one of the player's buildings of that kind, on the base or in Storage (the same building if it
  still exists); it moves there keeping its *current* level and tags (never the level it had when saved);
- buildings the layout has no place for go into Storage, ready to place by hand;
- a spot now taken by something that stays put (an obstacle such as a rock your game spawned, a building that can't
  move, a blocked area added since, a smaller grid) can't be used: its building goes into Storage too;
- loading never creates a building: a saved spot the player has nothing for stays empty.

If any spot stayed empty, one line says so: "Some buildings from this layout couldn't be placed." Obstacles stay where
they are. Loading clears undo.

Slots are kept on the player's machine (a save game named by **Loadout Save Slot**). To keep them on your server
instead, switch off **Save Loadouts Locally**, store the text **On Loadout Saved** gives you, and hand it back with
**Set Loadout Json** when the game starts. From code: Save Loadout, Load Loadout (no questions), Apply Loadout on the
Base for any layout.

**Remove All** in the build menu puts every building the player may remove into Storage (your Rules' Can Remove is
asked for each; obstacles stay), after a question, as one undo step: a clean slate to lay the base out again.

**From code.** **Get Layout** on the Base gives everything on it (every building with its ID, tile, turn, level, tags
and upgrade times) and **Load Layout** puts a layout back, replacing what is there (Rules not asked, no undo). **Layout To Json**
and **Layout From Json** turn a layout into text and back, to store anywhere: a save game slot, your server. The
text carries a version: one from a newer QuickBuilder is refused with a clear message, and older ones are upgraded.
A building the game no longer has (its asset deleted) is left out with a warning; the rest loads.
Upgrades that ran out while the layout was stored finish as it loads.

### Info screens *(full version)*

A building's **Info** button opens the **Info panel**: a dimmed screen with the building's name, its level ("Level 2
of 3", or "Being built") and its Description, and a Close button. Its Close button, Esc, a click outside it and the
gamepad's B close it.

![The Info panel: "Village Hall", "Level 1 of 3" and its description](../images/info-panel.jpg)

For a screen of your own (with the building's stats, production or upgrades, say), make a Blueprint child of
**QuickBuilder Info Widget**, lay it out as you like and fill it in its **On Show Building** event (Get Placed gives
the building; your own data can be looked up by its Id). Pick it on the building (**Buttons > Info Widget Class**) or
on the Base for every building (**Widgets > Info Widget Class**, advanced). Clear the Base's Info Widget Class to show
the description as a line in the building's buttons instead. To handle Info entirely yourself, bind the QuickBuilder
Player's **On Info Requested** (it fires when the building has no Info screen); open and close screens from code with
**Open Info** and **Close Info**.

**Confirm Placement** (Base > Buildings, advanced): with it on, a click puts a new building down without placing it,
and the Confirm buttons (Rotate, Cancel, Place) appear under it; click it again or Place to build. It is on for touch
by default and off for mouse and gamepad.

### Buildings with moving parts

A building's mesh can't move by itself. For a part that moves (a water wheel, windmill sails, a turning crane), give
the building a Blueprint: its **Actor Class**. The Blueprint holds the moving part as a second mesh and a component
that moves it. QuickBuilder places that Blueprint for every copy of the building, fits the part to the footprint
along with the building's mesh, and shows it in the building's preview, its icon and the building in a player's hand.

This walks through it with the tutorial's water mill: at the end, the Water Mill in your build menu has a turning
wheel. Do the [tutorial](../tutorial.md) first (you need its DA_WaterMill and
DA_MyCatalog). QuickBuilder comes with the wheel: **SM_QBTutorial_WaterWheel**, a separate mesh whose pivot is the
middle of the wheel, the point it turns about. *(full version)*

**Step 1. Make the Blueprint.** In the Content Browser, open your Content folder and click **Add > Blueprint
Class**. Under **All Classes**, search for **QuickBuilder Building Actor**, select it and click **Select**. Name it
**BP_WaterMill** and double-click it to open it.

**Step 2. Add the wheel.** In the **Components** panel (top left), click **Mesh** to select it. It is the
building's own mesh, which shows the mill house in the game. With Mesh selected, click **+ Add** and pick **Static
Mesh**. The new component appears under Mesh: name it **Wheel**, and set these in its Details:

- **Transform > Location**: **X -250, Y 150, Z 200**. That is where the wheel's hub sits on the mill house, in the
  mill mesh's own coordinates.
- **Transform > Mobility**: **Movable**, so it can turn.
- **Static Mesh**: click the box, type **WaterWheel** and pick **SM_QBTutorial_WaterWheel**. If nothing shows, click
  the gear in that list and tick **Show Plugin Content**.

The viewport shows the wheel on its own. That is expected: the mill house comes from the building asset when the
building is placed. You should now have this:

![The Components panel: BP_WaterMill, Root, Mesh with Wheel under it; the Wheel's Details: Location -250, 150, 200, Mobility Movable, Static Mesh SM_QBTutorial_WaterWheel](../images/moving-wheel.jpg)

**Step 3. Add what turns it.** Click **+ Add** again and pick **Rotating Movement**. In its Details, set
**Rotation Rate** to **X -36, Y 0, Z 0**.

- X turns the wheel about its axle, which runs from the front of the building to the back.
- 36 degrees a second is a tenth of a turn a second. The minus sign turns it the way the water pushes it.
- Z must be 0: the default (Z 180) would spin it flat, like a top.

![The Components panel with RotatingMovement selected; its Details: Rotation Rate -36, 0, 0](../images/moving-turning.jpg)

**Step 4. Tell it to turn the wheel.** A Rotating Movement turns the whole actor unless you tell it otherwise, and
that would spin the whole building. Click the **Event Graph** tab. It has a greyed-out **Event BeginPlay** node.

1. Drag **RotatingMovement** from the Components panel into the graph.
2. Drag from its blue pin, type **Set Updated Component** and pick it. RotatingMovement is now plugged into its
   **Target**.
3. Drag **Wheel** from the Components panel into the graph and connect its blue pin to **New Updated Component**.
4. Connect the white arrow on **Event BeginPlay** to the white arrow on **Set Updated Component**.
5. Click **Compile**, then **Save**.

Your graph should look like this:

![The Event Graph: Event BeginPlay into Set Updated Component, with Rotating Movement as Target and Wheel as New Updated Component](../images/moving-graph.jpg)

**Step 5. Give it to the building.** Open **DA_WaterMill**. Under **Advanced**, set **Actor Class** to
**BP_WaterMill**. The preview under **Fit** now shows the mill with its wheel, and so does the icon. Click **Save
All**.

![The Water Mill's Fit preview: the mill house with its water wheel, on its 3 x 3 tiles](../images/moving-result.jpg)

**Step 6. Build it.** DA_WaterMill is already in DA_MyCatalog, so press Play, then **B**, and place the Water Mill:
its wheel turns. The building in your hand shows the wheel too, standing still until you place it.

**For your own buildings,** the steps are the same:

- **Export the moving part as its own mesh**, with its pivot where it turns: the hub of a wheel, the bottom of a
  crane's mast. Leave it out of the building's mesh.
- **Attach it to Mesh, not Root.** On Mesh it sits on the building as modelled and is fitted to the footprint with it
  (moved and scaled the same way), and it shows in the preview and the icon. Its Location is the hub's position in
  the building mesh's own coordinates. To find that, drag the building's mesh into any level at 0, 0, 0 with no
  rotation, drag the part in, move it into place, and read its Location.
- **Pick the axis in Rotation Rate.** X turns about the front-to-back line (a building's front faces -X, so this is a
  wheel or sails on its front), Y about the left-to-right line, and Z about the vertical (a weather vane, a carousel).
- **Other kinds of movement work the same way:** an Interp To Movement, a Timeline in the Event Graph, anything a
  Blueprint can do. The preview, the icon and the building in hand show the Blueprint's static meshes as they are set
  in the Components panel, standing still.
- **Start and stop it with your game:** in the Blueprint's **On Tags Changed** event, call **Deactivate** on the
  Rotating Movement while the building has *State.Damaged*, and **Activate** when it's repaired. **On Level Changed**
  and **Get Placed Building** tell you its level, to change the part for each level.
- **Many copies?** Tick the Rotating Movement's **Update Only If Rendered**, so copies off screen don't move.

The demo windmill's sails are made exactly this way: open **BP_QBDemo_Windmill** (Plugins > QuickBuilder >
Blueprints) to compare. One limit: buildings drawn as a batch (walls, roads, Draw As Batch) have no actor, so they
can't have moving parts.

### Feel *(full version)*

The Base's **Feel** asset sets how building feels. Every effect can be turned down or off; make your own with Add >
Miscellaneous > Data Asset > **QuickBuilder Feel**.

| Group | Settings |
|---|---|
| Picking Up | Hold to Possess (pressing and holding a building lifts it; off: only its Move button does), Hold Duration |
| Carrying | Hover Height, Bob Height, Sway Amount (its weight: it swings back as it moves and wobbles to rest; 0 holds it upright) |
| Landing | Squash (0 lands without a bounce), Shake When Refused with its Shake Distance and Shake Duration (a building put where it can't go) |
| Effects | Dust and its colour, Tile Flash and its colour, Focus On Select |
| Rumble | Gamepad rumble as a building lands, lifts or is refused |
| Sounds | Pick, Place, Refuse, Rotate, Remove, Select, Undo: short, soft sounds of QuickBuilder's own (undo and redo silent by default). Drag in your own to replace any, or clear it for silence. The Base's Sound Effects switches them all off |

Fine-tuning (bob speed, sway speed and settle, drop and bounce times, dust size and time, and so on) is under each
group's advanced arrow. The dust and flash draw as two batches however much plays, and nothing ticks once they
settle. For effects of your
own as a building lands, implement **On Placed Feel** in your Building Actor Blueprint.

