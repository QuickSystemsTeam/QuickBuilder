# QuickBuilder Editor Library

Editor-only tools for Editor Utility Blueprints and Python.

## Blueprint functions

| Of | Function | Kind | What it does |
|---|---|---|---|
| Editor Library | Generate Building Icon(Building, 256) | Call | Renders the building's first level, fitted, on a clear background and sets it as its Icon: a texture T_<name>_Icon next to the building asset (made again over the old one each time). Assets are only ever made in the project: next to their source when it is there, otherwise in /Game/QuickBuilderBuildings. |
| Editor Library | Has Made Icon(Building) | Pure | True when the building's Icon is one Generate Icon made for it (T_<name>_Icon beside it), not a texture of your own. |
| Editor Library | Refresh Made Icon(Building, 256) | Call | Keeps a made icon in step with the building: makes one when it has none and its first level has a mesh, and remakes a made one (HasMadeIcon). A texture of your own is left alone. Returns the icon made, or null. The Building's Details call this when its look or fit changes. |
| Editor Library | Bake Fitted Meshes(Building) | Call | For each level whose mesh the Fit changes: a copy of the mesh with the fit built in (<mesh>_Fitted, next to the original, which is left as it was), set on that level. Fit Mode then becomes Keep Size, with no offsets. Fitted for the building's Preview Tile Size. Returns the new meshes. |
| Editor Library | Create Building From Mesh(Mesh, nullptr, true) | Call | Makes a QuickBuilder Building from a mesh: DA_<mesh name> next to it, with a footprint that holds the mesh, Fit Inside, a display name from the mesh's, and (bGenerateIcon) its icon. Adds it to Catalog, if given. |
| Editor Library | Suggest Footprint(Mesh, 200.f, 10.f) | Pure | The smallest footprint (in tiles) that holds the mesh as modelled, with Margin each side. |
