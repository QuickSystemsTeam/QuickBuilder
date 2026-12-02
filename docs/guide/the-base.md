# The Base


The **QuickBuilder Base** actor is one base: its grid, the buildings on it, and everything about how players build
there. A level can have several. All its settings are in the Details panel under the **QuickBuilder** categories.

| Setting | What it does | Default |
|---|---|---|
| Grid > Grid Size | Tiles along X and Y. Any rectangle, for example 20 x 40 | 20 x 20 |
| Grid > Tile Size | Width of one tile, in cm. Buildings are sized in tiles, so this scales the whole base | 200 |
| Grid > Ground | Generated: the Base makes its own ground, sized to the grid plus the border. None: the grid sits on your own floor or terrain at the Base's height | Generated |
| Grid > Ground Border | Tiles of ground past each edge of the grid | 2 |
| Grid > Ground Material *(full version)* | Your own material for the generated ground. World-aligned materials work best | QuickBuilder's grass |
| Grid > Blocked Areas | Rectangles of tiles nobody may build on, such as a river or a road. Shaded dark on the grid | none |
| Grid > Blocked Area Color | The shade of blocked tiles; alpha sets how see-through it is | near-black, 90% |
| Grid > Show Grid Outside Build Mode | Start with the grid shown while not building. Players switch it either way with the Grid button | off |
| Grid > Show Tile Numbers | Number the grid's edges in play whenever the grid lines show, so players can find tiles. The editor always shows them | on |
| Buildings > Catalog | The buildings players can place here | the sample catalog |
| Buildings > Starting Layout | Buildings the Base places by itself when play starts, shown in the editor so you can lay them out | none |
| Rules > Rules Class | Your game's answers while players build (see [Rules](../guide/rules-your-games-decisions.md)) | allows everything |
| Camera > Camera Mode | Which camera the player sees through (see [the build camera](../guide/the-build-camera.md)) | Build Mode Only |
| Camera > Camera Profile *(full version)* | How the build camera looks and moves | Angled |
| Look and Feel > UI Style | The font, colours, sizes and icons of all the buttons and menus (see [Restyling the build UI](../guide/restyling-the-build-ui.md)) | DA_QB_UIStyle_Default |
| Look and Feel > Feel *(full version)* | How building feels: lifting, carrying, landing, effects, rumble, sounds (see [Feel](../guide/building-in-play.md#feel-full-version)) | DA_QB_Feel_Default |
| Look and Feel > Sound Effects | Building's sound effects. Players can switch them too: QuickBuilder Player > Set Sound Effects Enabled, from your settings menu. Lite's sounds are fixed; the full version's are set in the Feel | on |
| Widgets > Info Widget Class *(full version, advanced)* | The screen every building's Info button opens (see [Info screens](../guide/building-in-play.md#info-screens-full-version)). Empty: Info shows the description as a line instead | the built-in Info panel |
| Buildings > Confirm Placement: Mouse, Gamepad *(full version, advanced)* | A building waits for Place before it's built | off |
| Widgets *(advanced)* | The widget classes, for replacing a widget's layout with your own Blueprint child (see [Restyling the build UI](../guide/restyling-the-build-ui.md)). Clear Build Button Widget Class to use only keys or your own buttons | QuickBuilder's own |
| Input *(advanced)* | The mapping contexts and Input Actions build mode listens to, and Auto Add Player Component | see [Building in play](../guide/building-in-play.md) |

The grass never visibly repeats, at any grid size: it is built from noise at several scales that never line up.

### Blocked areas

Use blocked areas for ground nobody may build on: a river, a road, a cliff edge. Each entry is a **Tile** (the
area's corner with the lowest X and Y) and a **Size** in tiles. Blocked tiles are shaded in the editor and in build
mode, with the grid lines drawn over them. Players can never place a building on them, and Starting Layout entries
on them are not placed (see below). For something players may clear later, such as a rock or a tree, use an
obstacle building instead.

### Tile coordinates

In the editor, the grid is numbered along two of its edges: the column numbers (X) beside the first row of tiles
and the row numbers (Y) beside the first column, both starting at 0 in the same corner. Read a tile's column and
row to find it, such as (1, 4). X grows along the Base's +X, Y along its +Y; turning
the Base turns its numbering with it. The numbers show every tile on grids up to 40 tiles, every fifth tile up to
200, and every tenth beyond. In play they show with the grid lines; switch off **Show Tile Numbers** to hide them
from players.

### Starting layout

Add entries to **Starting Layout** with a **Building**, a **Tile** and a **Rotation** (quarter turns, 0 to 3). They
appear in the editor viewport as you edit them and are placed when play starts. An entry that overlaps an earlier
entry, a blocked area or the grid's edge shows red tiles under it in the editor; it is skipped when play starts,
with a warning in the Output Log. Obstacles (rocks, trees) are usually placed this way.

Buildings placed while playing in the editor are gone when you stop: play never changes your level.

**Editor tools *(full version)*: keep a base you built in Play.** Laying out a starting base by typing tiles is
slow, so build it in Play instead. While playing in the editor, select the Base in the Outliner and press one of
these in its Details (Quick Builder Tools, under the settings):

- **Keep Layout** copies what is built into the level's own Base's Starting Layout, with each building's level.
  Save the level afterwards.
- **Save Layout As Asset** stores it as a **QuickBuilder Layout** asset (in Content/QuickBuilderLayouts) to share
  between levels: set it as any Base's **Starting Layout Asset**, which is placed instead of the Starting Layout list.

These are for you, in the editor only. Players save their own layouts in the game (see
[Layouts](../guide/building-in-play.md#layouts-full-version)).

### Obstacles

An obstacle, such as a rock or a tree, is an ordinary Building asset with **Placement > Is Obstacle** on. That keeps it
out of the build menu; everything else works as for any building. You place obstacles yourself, as Starting Layout
entries: one entry per rock or tree, at the tile you want. Players clear one by selecting it and pressing Remove (or
with Remove in the build menu); it is cleared, never put into Storage. Your Rules' **Can Remove** decides whether they
may, for example only if they can pay (see [Example: pay to clear a rock](../guide/rules-your-games-decisions.md#example-pay-to-clear-a-rock)). Switch off
**Can Remove** on an obstacle that must stay.

The demo village's trees and rocks are placed this way: open LV_QBDemo_Village, select the Base and look at its
Starting Layout. QuickBuilder doesn't scatter obstacles by itself. For random ones, have your game pick tiles at play
start and call the Base's **Place Building** for each (**Is Area Free** says first whether one fits; Place Building
returns false where it doesn't).

### Mesh sizes

Any mesh works: its building's **Fit** settings put it on its tiles whatever its size and pivot (see [Your own
meshes](../guide/buildings.md#your-own-meshes-full-version)). If you model buildings yourself, model each to its footprint minus a small
margin, with the pivot at the centre of its base; then they need no fitting at all. With 10 cm of margin on each
side:

| Footprint | 200 cm tiles (default): mesh base | 100 cm tiles: mesh base | Suggested height (200 cm tiles) |
|---|---|---|---|
| 1 x 1 | 180 x 180 cm | 80 x 80 cm | 50-300 cm (walls, props, trees) |
| 2 x 2 | 380 x 380 cm | 180 x 180 cm | 250-600 cm (cottages) |
| 3 x 3 | 580 x 580 cm | 280 x 280 cm | 400-900 cm |
| 4 x 4 | 780 x 780 cm | 380 x 380 cm | 600-1,400 cm (windmills, landmarks) |
| N x M | (N x 200 - 20) x (M x 200 - 20) cm | (N x 100 - 20) x (M x 100 - 20) cm | - |

