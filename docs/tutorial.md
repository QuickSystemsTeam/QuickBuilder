# Tutorial: your first base in five minutes


1. **Enable the plugin.** Edit > Plugins, search for QuickBuilder, tick it, and restart the editor.
2. **Open a level.** Any level works. For a clean start: File > New Level > Basic.
3. **Add a base.** In the Place Actors panel, search for **QuickBuilder Base** and drag it into the level. A 20 x 20
   grid of 2 m tiles appears on a grass ground.
4. **Press Play.** Click **Build** in the bottom-right corner, or press **B** (gamepad: top face button). The view
   glides to a camera looking down at the base, and the grid lines and the build menu appear. Move around with
   W A S D, the mouse wheel and the middle mouse button (see [the build camera](guide/the-build-camera.md)).
5. **Place a building.** Click **Windmill** in the build menu: it follows the mouse, and the tiles under it turn
   green where it fits and red where it doesn't. Press **R** to rotate it. Left-click to place it. You can also drag
   it straight from the menu onto the grid and let go.
   ![The build menu on the left, a cottage in hand on green tiles, and its hint: Place, Rotate, Cancel](images/placing.jpg)
6. **Change your mind.** Right-click or press Esc to put the building back. To remove a placed building, click
   **Remove** in the build menu, then click the building; click Remove again (or right-click) to stop removing.
7. **Leave build mode.** Click **Done** or press **B** again, then stop playing (Esc).

Next, your own building. QuickBuilder comes with a mesh to practice on: **SM_QBTutorial_WaterMill**, a water mill.
It is modelled the way meshes often arrive from an artist or a store: about 7.5 m across, with its pivot under the
mill house rather than the middle of the model. Its wheel is a separate mesh, which you put on and make turn
afterwards, in [Buildings with moving parts](guide/building-in-play.md#buildings-with-moving-parts). *(full version)*

8. **Make the building.** In the Content Browser, open your Content folder and click Add > Miscellaneous > Data Asset,
   pick **QuickBuilder Building** and name it **DA_WaterMill**. Double-click it. At the top, under **Building >
   Levels > Level 1**, set **Mesh**: click the box, type **WaterMill** and pick **SM_QBTutorial_WaterMill** (if
   nothing shows, click the gear in that list and tick **Show Plugin Content**). The preview under **Fit** shows the
   mill, and **Build Menu > Icon** fills in by itself: QuickBuilder makes the icon from the mesh.
9. **Set its footprint and fit.** Set **Footprint** to **3** and **3**: the mill now covers 3 x 3 tiles (6 x 6 m on
   the default 2 m tiles). The mill is bigger than that, so **Fit Mode: Fit Inside** (the default) shrinks it until it
   sits on its tiles with a 10 cm margin, and **Center On Footprint** (on) puts the middle of the model, not its
   pivot, over the middle of the tiles. To see why that matters, set Fit Mode to **Keep Size**: the mill spills over
   its tiles. Set it back to **Fit Inside**. Then, under **Build Menu**, set **Display Name** to **Water Mill** and
   **Category** to **Production**, and click **Save All** (the icon is a new texture beside the building).
   ![The Water Mill building asset: Levels with the mill's mesh at the top, Footprint 3 x 3, and the Fit preview showing the mill on its tiles](images/building-asset.jpg)
10. **Make a catalog and give it to the Base.** A catalog is the list of buildings a Base's build menu offers. Add >
    Miscellaneous > Data Asset > **QuickBuilder Catalog**, name it **DA_MyCatalog** and open it. Under **Buildings**,
    click **+** twice and pick **DA_WaterMill** and **DA_QBDemo_Windmill**. Save. Then select the Base in the level,
    and in its Details under **Quick Builder > Buildings** set **Catalog** to **DA_MyCatalog**.
11. **Build it.** Press Play, then **B**. The Water Mill is in the build menu with its icon: place it. To give it its
    turning wheel, follow [Buildings with moving parts](guide/building-in-play.md#buildings-with-moving-parts) next.

**Next time, quicker.** Right-click any Static Mesh in the Content Browser > **Create QuickBuilder Building in
Catalog** and pick a catalog: it makes the building next to the mesh with a footprint that holds it, the fit and the
icon, and adds it to that catalog, so steps 8 to 10 are one click. Check its Footprint and Fit afterwards (see
[Your own meshes](guide/buildings.md#your-own-meshes-full-version)).

**In QuickBuilder Lite,** steps 8 to 11 differ: Lite has no water mill, no Fit and no automatic icon, and shows each
mesh exactly as it is modelled. Make your building the same way (step 8), but from a mesh modelled to its footprint
(see [Mesh sizes](guide/the-base.md#mesh-sizes)): to practice, use the demo cottage, **SM_QBDemo_Cottage_L1**, with **Footprint 2 x 2**.
Then add it to a catalog and play (steps 10 and 11). Lite's demo village is **Plugins > QuickBuilder Lite > Maps >
LV_QBLiteDemo_Village**: the same village with Lite's features.

**Try the demo village** *(full version)*. In the Content Browser, turn on Settings > **Show Plugin Content**, then
open **Plugins > QuickBuilder > Maps > LV_QBDemo_Village** and press Play. A small island village is set up with the
Base's settings only, nothing else: the Village Hall leads the Base Level (upgrade it to unlock walls and more), a
cottage takes a few seconds to build, paths join up as you drag them, the windmill's sails turn, trees and rocks can be
cleared, and the pond is a Blocked Area. Select the Base in the Outliner to see how.

![The demo village: the Village Hall, a cottage, paths, trees, rocks and the pond, and the Recenter, Grid and Build buttons](images/village.jpg)

