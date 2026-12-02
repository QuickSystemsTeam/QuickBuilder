# Buildings


A **QuickBuilder Building** data asset holds everything about one building. Make one per building; make a Blueprint
child of QuickBuilder Building to add your own fields, such as a cost or hit points. Its Details list what matters
most first: its look and footprint, then how its mesh fits, then how the build menu shows it.

| Setting | What it does | Default |
|---|---|---|
| Building > Levels > Level 1 > Mesh | The mesh shown when placed. Each level after it is one it can be upgraded to | none |
| Building > Levels > Level 1 > Build Time *(full version)* | How long a new one takes to build (see [Upgrades](../guide/building-in-play.md#upgrades-full-version)) | 0 (at once) |
| Building > Levels > Level 1 > Arm Mesh *(full version)* | A joining piece's arm (see [Walls, fences and roads](#walls-fences-and-roads-full-version)); leave it empty for any other building | none |
| Building > Footprint | Tiles covered along X and Y, before any rotating | 1 x 1 |
| Fit *(full version)* | How each level's mesh is fitted to the footprint, with a preview (see [Your own meshes](#your-own-meshes-full-version)) | Fit Inside, 10 cm margin, centred, on the ground |
| Build Menu > Display Name | The name in the build menu | the asset's name |
| Build Menu > Icon | The picture on its build-menu entry. *(Full version:)* made from the first level's mesh as soon as there is one, and remade when the mesh or its fit changes (see [Icons](#icons-full-version)) | none (name only) |
| Build Menu > Description | A short line about the building | empty |
| Build Menu > Category | The build-menu heading it is listed under | General |
| Placement > Can Rotate | Players may rotate it in 90 degree steps | on |
| Placement > Can Move | Players may move it once placed (your Rules' Can Place is asked where it goes) | on |
| Placement > Can Remove | Players may remove it (your Rules are asked as well) | on |
| Placement > Is Obstacle | A rock, tree or similar: placed by the Base's Starting Layout (or your game), never offered in the build menu, cleared like any building when Can Remove and your Rules allow it (see [Obstacles](../guide/the-base.md#obstacles)) | off |
| Construction > Show Construction, Under Construction Mesh *(full version)* | What shows round it while it is built or upgraded (see [Upgrades](../guide/building-in-play.md#upgrades-full-version)) | on, built scaffolding |
| Joining > Joins Neighbours, Joins With *(full version)* | A wall, fence or road piece that joins its neighbours and is dragged out in lines (see below) | off |
| Buttons > Actions *(full version)* | Your own buttons beside its Move and Rotate buttons, such as Upgrade or Collect: an Id your game checks, a Label and an optional Icon (white on transparent; it is tinted like the others). Choosing one fires On Action Chosen | none |
| Buttons > Info Widget Class *(full version)* | A screen of your own for its Info button | the Base's |
| Advanced > Draw As Batch *(full version)* | Draw every copy together, for thousands of simple pieces (walls, roads, trees). Copies have no actor of their own: no Blueprint behaviour, no landing bounce | off |
| Advanced > Actor Class | The actor spawned for each placed copy. Pick your own Blueprint child of QuickBuilder Building Actor to give it your game's behaviour or moving parts (see [Buildings with moving parts](../guide/building-in-play.md#buildings-with-moving-parts)) | QuickBuilder Building Actor |

### Your own meshes *(full version)*

**Making a building from a mesh.** Right-click a Static Mesh in the Content Browser > **Create QuickBuilder
Building**: a building asset appears next to it (DA_ and the mesh's name) with a footprint big enough for the mesh, a
readable name, the mesh fitted, and its icon. **Create QuickBuilder Building in Catalog** does the same and adds it to
the catalog you pick, so it is in the build menu straight away. Select several meshes to make several buildings.
A mesh outside your project (the engine's content, or a plugin installed in the engine) can't be saved beside, so its
building, icon and baked meshes go to Content/QuickBuilderBuildings instead.

**Fit.** Meshes come in every size and with their pivot anywhere. A building's **Fit** settings put each level's mesh
on the footprint, and the preview under them shows the result on the footprint's tiles as you change them (pick
which level with **Level**):

| Setting | What it does | Default |
|---|---|---|
| Fit Mode | **Fit Inside** shrinks a mesh too big for the footprint until it fits (one that fits keeps its size); **Fill** scales it up or down until it fills the footprint; **Keep Size** never scales. Scaling always keeps the mesh's proportions | Fit Inside |
| Edge Margin | Space kept between the mesh and the footprint's edges, so neighbours don't touch | 10 cm |
| Center On Footprint | Puts the middle of the mesh over the middle of the footprint. Off: the mesh's pivot is | on |
| Place On Ground | Stands the mesh's lowest point on the ground. Off: its pivot is | on |
| Rotation Offset | Rotates the mesh first, for one modelled facing another way | 0 |
| Mesh Offset | Moves the fitted mesh, for a final touch | 0 |
| Preview Tile Size *(advanced)* | The tile size the preview, Bake and Generate Icon use. In play, the Base's Tile Size is used, so the same building fits any Base | 200 cm |

A mesh modelled to the sizes above with its pivot at the centre of its base looks the same with or without fitting;
turn Center On Footprint off for a mesh that leans to one side on purpose (a sail, a crane arm), so its pivot, not
its middle, stays on the footprint's centre (the demo windmill does this). Walls, fences and roads are modelled to
the tile and never fitted.

**Bake Fitted Mesh** (under the preview) saves a copy of each level's mesh with the fit built in, next to the
original (which is left as it was), and switches the building to the copies with Fit Mode Keep Size. Use it to ship
a corrected mesh, or when other tools should see it as fitted. It fits for the Preview Tile Size. Save the new meshes
with the building.

**Moving what was made.** The buildings, icons and baked meshes these tools make are ordinary assets: move or rename
them in the Content Browser (drag them to a folder > Move Here) and Unreal updates everything that uses them. Then
right-click the old folder > **Fix Up Redirectors** to tidy it.

All of these are also in the **QuickBuilder Editor Library** for Editor Utility Blueprints and Python, to make many
buildings at once.

### Icons *(full version)*

A building's build-menu icon is made for you. As soon as its first level has a mesh, QuickBuilder renders that mesh,
fitted, on a clear background into a texture next to the building (T_ and the building's name, then _Icon) and sets it
as **Build Menu > Icon**. When you change the mesh, the footprint or the fit, the icon is made again, in the same
texture. Save the texture with the building (Save All).

**Your own icon.** Set **Icon** to any texture of yours (a square picture on a clear background looks best). QuickBuilder
never replaces an icon it didn't make. To go back to a made one, press **Generate Icon** under Icon.

**No icon.** Clear Icon and the build menu shows the building's name only. (Changing its mesh or fit makes one again.)

### Walls, fences and roads *(full version)*

A joining piece is two meshes: a **centre** (the level's Mesh: a post, a pillar, a road's middle) and an **arm** (the
level's Arm Mesh), modelled along +X from the centre to the edge of its tile, with the pivot at the tile's centre.
Each piece shows an arm towards every neighbour it joins, so two neighbours' arms meet at their shared edge: straight
runs, corners, T-junctions and crossings all come from the same two meshes.

To make one: a 1 x 1 building with **Joining > Joins Neighbours** on, a Mesh and an Arm Mesh, and Can Rotate off (the
arms turn by themselves). Pieces join copies of themselves; to make different pieces join each other (a wooden wall
and a stone wall), give them the same **Joins With** name. For many pieces, switch on **Draw As Batch**.

Players drag them out: press on the grid and drag, and the line follows along one axis, then turns once to reach the
cursor; let go to build it. **R** turns the corner the other way, right-click or Esc drops the line. With a gamepad,
A starts the line, the left stick or the d-pad stretches it, A builds it (RB turns its corner, B drops it). Your
Rules' Can Place is asked for every piece in turn, so a cost can run out part way along; tiles it can't go on are
skipped. The whole line is one undo step. The piece stays in hand for the next line.

The demo **Wall** (Plugins > QuickBuilder > Data > Buildings) is a wooden palisade at level 1 and a stone wall at
level 2, drawn as a batch. The demo **Path** joins only other paths (its own Joins With name).

![A wooden wall along the village's edge, turning a corner, and the path from the hall's door](../images/walls.jpg)

