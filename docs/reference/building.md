# QuickBuilder Building

The data asset for one building.

## Settings

| Of | Category | Setting | What it does | Default |
|---|---|---|---|---|
| Building | Building | Footprint | How many tiles it covers, across and deep. | 1 x 1 |
| Building | Build Menu | Display Name | The name players see. Empty uses the asset's name. |  |
| Building | Build Menu | Icon | Its picture in the build menu. Made from the first level's mesh as soon as there is one, and remade when the mesh or its fit changes. Set your own texture to use that instead (it is then left alone); Generate Icon goes back to a made one. With no icon the menu shows the name only. | none |
| Building | Build Menu | Description | A short line about it, shown by Info. |  |
| Building | Build Menu | Category | The heading it's listed under in the build menu, like Production. |  |
| Building | Construction | Show Construction | Something shows round it while it is built or upgraded: its Under Construction Mesh, or (none set) scaffolding built to its size from the Base's parts. Off: nothing shows. | on |
| Building | Construction | Under Construction Mesh | Shown round it while it is built or upgraded instead of the built scaffolding, with its current level inside. Model it to the footprint, pivot at the centre of its base. | none |
| Building | Fit | Fit Mode | How each level's mesh is fitted to the footprint, so any mesh sits right on its tiles whatever its size and pivot. The preview below shows the result. Not used for joining pieces (walls), which are modelled to the tile. | Fit Inside |
| Building | Fit | Edge Margin | Space kept between the mesh and the footprint's edges, on every side (Fit Inside and Fill). | 10f |
| Building | Fit | Center On Footprint | Puts the middle of the mesh over the middle of the footprint, wherever its pivot is. Off: its pivot is. | on |
| Building | Fit | Place On Ground | Stands the mesh's lowest point on the ground, wherever its pivot is. Off: its pivot is on the ground. | on |
| Building | Fit | Rotation Offset | Turns the mesh first, for one modelled facing another way (degrees). | 0f |
| Building | Fit | Mesh Offset | Moves the fitted mesh, for a final touch. | 0 |
| Building | Fit | Preview Tile Size *(advanced)* | The tile size the preview, Bake Fitted Mesh and Generate Icon use. In play the Base's Tile Size is used. | 200f |
| Building | Placement | Can Rotate | Players can rotate it. | on |
| Building | Placement | Can Move | Players can move it once placed. | on |
| Building | Placement | Can Remove | Players can remove it. | on |
| Building | Placement | Is Obstacle | A rock, tree or similar: placed by the level, never in the build menu, cleared like a building. | off |
| Building | Joining | Joins Neighbours | A wall, fence or road piece: it joins the same pieces next to it, and players drag it out in a line. Needs a 1 x 1 footprint and an Arm Mesh. | off |
| Building | Joining | Joins With | Pieces with the same name here join each other, like Stone Wall and Wooden Wall both named Walls. Empty: it joins only copies of itself. |  |
| Building | Advanced | Draw As Batch | Draw every copy together as one batch, for thousands of simple pieces. Copies then have no actor of their own: no Blueprint behaviour and no landing bounce. | off |
| Building | Advanced | Actor Class | The actor placed for it. Pick your own Blueprint child to add your game's behaviour or moving parts: static meshes you attach to its Mesh component are fitted with the building and shown in its preview and icon. |  |
| Building | Buttons | Actions | Your own buttons for it, like Upgrade. Each fires On Action Chosen. |  |
| Building | Buttons | Info Widget Class | A screen of your own for its Info button. Empty uses the Base's. |  |
| Building Level | Level | Mesh | The mesh shown at this level. Model it with its pivot at the centre of its base; see the docs for the recommended size per footprint (for example 380 x 380 cm for a 2 x 2 building on 200 cm tiles). | none |
| Building Level | Level | Arm Mesh | For a piece that joins its neighbours: the arm, modelled along +X from the centre to the tile's edge. One shows towards each neighbour it joins; Mesh is the centre. | none |
| Building Level | Level | Build Time | How long reaching this level takes, in real time (it carries on while the game is closed); 0: at once. For the first level, how long a new one takes to build after a player places it (with scaffolding, a timer bar, Finish Now and Cancel, as for upgrades); for later levels, how long upgrading to it takes. | 0f |
| Building Level | Level | Materials *(advanced)* | Optional: materials replacing the mesh's own at this level, slot by slot (an empty entry keeps that slot's), so one mesh can look different at each level: stone instead of wood, a new colour. A level that sets neither Mesh nor Materials looks like the level before it. |  |
| Building Action | QuickBuilder | Id | What your game checks in On Action Chosen, such as Upgrade. |  |
| Building Action | QuickBuilder | Label | The button's text, under its icon. Empty shows the Id. |  |
| Building Action | QuickBuilder | Icon | The button's icon: a white picture on a transparent background, tinted like QuickBuilder's own. Empty shows the Label alone. | none |

## Blueprint functions

| Of | Function | Kind | What it does |
|---|---|---|---|
| Building | Get Display Name() | Pure | The display name, or the asset's name when Display Name is empty. |
| Building | Get Mesh For Level(Level) | Pure | The mesh for a level, falling back to the nearest lower level that has one. Null if none has a mesh. |
| Building | Get Mesh Fit(In Mesh, Tile Size) | Pure | Where a mesh sits on this building's footprint (relative to the footprint's centre on the ground) on tiles TileSize wide, after its Fit settings. It is fitted together with the parts its Actor Class attaches to the Mesh component, as they are modelled. Identity for joining pieces. |
| Building | Get Level Mesh Fit(Level, Tile Size) | Pure | GetMeshFit for a level's mesh. |
| Building | Has Level After(Level) | Pure | True if a building at this level has a level above it to upgrade to. |
