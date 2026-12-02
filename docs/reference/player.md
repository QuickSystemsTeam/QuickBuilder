# QuickBuilder Player

The component on the player controller: build mode, placing, selecting, the camera and the build UI, from your own UI or code.

## Blueprint functions

| Of | Function | Kind | What it does |
|---|---|---|---|
| Player Component | Set Base(New Base) | Call | The Base this player builds on. Set automatically by the Base unless you set it first. |
| Player Component | Get Base() | Pure | The Base this player builds on, or none. |
| Player Component | Get Catalog Widget() | Pure | The build menu while build mode is open, otherwise none. |
| Player Component | Get Build Button Widget() | Pure | The on-screen build-mode button while the player uses a Base, otherwise none. |
| Player Component | Enter Build Mode() | Call | Starts build mode: the grid, the build menu and the corner buttons show, and (Camera Mode Build Mode Only) the view glides to the build camera. The Build button and key call it. |
| Player Component | Exit Build Mode() | Call | Ends build mode: anything in hand is put back, and the undo history is cleared. What was built stays. |
| Player Component | Toggle Build Mode() | Call | Enters build mode, or leaves it. |
| Player Component | Is In Build Mode() | Pure | True while the player is in build mode. |
| Player Component | Begin Placing(Building) | Call | Starts positioning a building under the cursor; Select places it. Enters build mode if needed. |
| Player Component | Confirm Placement() | Call | Places the building being positioned, if every tile under it is free. Returns true if it was placed. |
| Player Component | Cancel Placement() | Call | Stops positioning without placing anything. |
| Player Component | Rotate Placement() | Call | Rotates the building being positioned a quarter turn. |
| Player Component | Is Placing() | Pure | True while a building is in hand: being positioned, or moved. |
| Player Component | Get Placing Building() | Pure | The building being positioned, or none. |
| Player Component | Is Placement Valid() | Pure | True while the building being positioned may be placed where it is: every tile free, and the Rules allow it. |
| Player Component | Begin Removing() | Call | Starts remove mode: Select removes the building under the cursor, if it may be removed. |
| Player Component | Stop Removing() | Call | Ends remove mode. |
| Player Component | Is Removing() | Pure | True while remove mode is on. |
| Player Component | Remove Building At(Tile) | Call | Removes the building covering a tile, as a player would: only if its Can Remove setting and the Rules allow it. Returns true if a building was removed. |
| Player Component | Toggle Grid() | Call | Shows or hides the grid for the mode the player is in (build mode, or not), remembered for each. The Grid button calls it; outside build mode the grid starts as the Base's Show Grid Outside Build Mode. |
| Player Component | Is Grid Shown() | Pure | True if the grid shows now. |
| Player Component | Reset View() | Call | Brings the build camera back to its start view, centred on the base. The Reset View button and key call it. Does nothing while the player isn't looking through the build camera. |
| Player Component | Can Reset View() | Pure | True while Reset View can act: the player is looking through the build camera. |
| Player Component | Set Sound Effects Enabled(Enabled) | Call | Switches building's sound effects on or off for this player, for your settings menu. Until called, the Base's Sound Effects setting decides. |
| Player Component | Are Sound Effects Enabled() | Pure | True if building's sound effects play for this player. |
| Player Component | Toggle Controls() | Call | Opens or closes the Controls panel (build mode only). The Controls button calls it. |
| Player Component | Get Controls Widget() | Pure | The open Controls panel, or none. |
| Player Component | Undo() | Call | Reverses the player's last place, move, rotate or remove in this build session (Ctrl+Z). Your Rules' Can Place is asked, with From Undo set, before a building comes back. False if there is nothing to undo or the Rules said no. Leaving build mode clears the history. |
| Player Component | Redo() | Call | Does again what Undo reversed (Ctrl+Y or Ctrl+Shift+Z). |
| Player Component | Can Undo() | Pure | True if there is something to undo in this build session. |
| Player Component | Can Redo() | Pure | True if there is something undone to do again. |
| Player Component | Select(Building Id) | Call | Selects a placed building: its tiles are marked and its Selected panel opens. Enters build mode if needed. False if no building has this ID. Clicking (tapping) a building in build mode selects it. |
| Player Component | Deselect() | Call | Closes the selected building's buttons and unmarks its tiles. |
| Player Component | Get Selected(Out Placed) | Pure | The selected building. False if none is selected. |
| Player Component | Has Selection() | Pure | True while a building is selected. |
| Player Component | Begin Moving(Building Id) | Call | Picks up a placed building to move it: it follows the cursor (or the middle of the screen with a gamepad) from where it was grabbed; Confirm Placement puts it down, Cancel Placement puts it back. False if it can't move. |
| Player Component | Is Moving() | Pure | True while a placed building is being moved (Is Placing is true as well). |
| Player Component | Get Placing Preview() | Pure | The building in hand while placing or moving (hidden until it has a spot), or null. |
| Player Component | Rotate Selected() | Call | Rotates the selected building a quarter turn clockwise about its centre. If it doesn't fit rotated where it stands, it is picked up rotated, to be put down somewhere it fits. |
| Player Component | Rotate Selected By(Quarter Turns) | Call | As Rotate Selected, by a number of quarter turns: negative turns anticlockwise. |
| Player Component | Remove Selected() | Call | Removes the selected building, if it can be removed and your Rules allow it. |
| Player Component | Get Building Screen Rect(Building Id, Out Rect, Out Ground Bottom) | Pure | Where a placed building shows on screen, in viewport pixels: its model's outline, and the bottom of its tiles. For your own widgets that sit by a building. False if it isn't placed or isn't in view. |
| Player Component | Get Selected Panel Widget() | Pure | The selected building's buttons, or none. |
| Player Component | Get Placing Tile() | Pure | The tile the building in hand would be placed at now. |
| Player Component | Upgrade Selected() | Call | Starts upgrading the selected building to its next level, if your Rules' Can Start Upgrade allows it. |
| Player Component | Upgrade Selected Line() | Call | Upgrades the selected wall's whole straight run (Base: Get Line): every piece your Rules allow. Returns how many started. |
| Player Component | Finish Selected Upgrade Now() | Call | Finishes the selected building's upgrade now, if your Rules' Can Finish Upgrade Now allows it. |
| Player Component | Cancel Selected Upgrade() | Call | Stops the selected building's upgrade (refund in the Base's On Upgrade Cancelled). |
| Player Component | Ask Upgrade Selected(Whole Row) | Call | The Upgrade and Row buttons: asks first when the Base's Confirm Upgrades is on (the Upgrade Confirm panel, the row's pieces pulsing), otherwise upgrades straight away. |
| Player Component | Confirm Upgrade() | Call | The confirmation's Upgrade: upgrades what it asked about and closes it. |
| Player Component | Close Upgrade Confirm() | Call | Closes the upgrade confirmation without upgrading. |
| Player Component | Is Confirming Upgrade() | Pure | True while the upgrade question is open. |
| Player Component | Ask Remove All() | Call | The build menu's Remove All: asks first, then puts every building the player may remove into Storage. |
| Player Component | Remove All Buildings() | Call | Puts every building the player may remove into Storage (your Rules asked for each; obstacles stay) as one undo step: nothing is lost, ready to lay out again. Returns how many were stored. |
| Player Component | Toggle Loadouts() | Call | Opens or closes the Layouts panel (the corner Layouts button). |
| Player Component | Close Loadouts() | Call | Closes the Layouts panel. |
| Player Component | Is Loadouts Open() | Pure | True while the Layouts panel is open. |
| Player Component | Ask Save Loadout(Slot Index) | Call | Saves the base as it is now to a slot (asking first when the slot holds a layout already). |
| Player Component | Ask Load Loadout(Slot Index) | Call | Loads a slot's layout (asking first: the base is replaced). |
| Player Component | Save Loadout(Slot Index) | Call | Saves the base to a slot now, without asking. |
| Player Component | Load Loadout(Slot Index, Out Skipped) | Call | Loads a slot now, without asking (see the Base's Apply Loadout); clears the undo history. OutSkipped names the buildings that couldn't be built. |
| Player Component | Close Dialog() | Call | Closes the yes-or-no question on screen, if any. |
| Player Component | Choose Action(Action Id) | Call | Fires On Action Chosen for the selected building. The Selected panel's Action buttons call it. |
| Player Component | Open Info(Building Id) | Call | Opens a building's Info screen (its own Info Widget Class, else the Base's). False if it has none. |
| Player Component | Close Info() | Call | Closes the Info screen, if one is open. |
| Player Component | Has Info Widget(Placed) | Pure | True if this building's Info button opens an Info screen (rather than showing its description). |
| Player Component | Get Info Widget() | Pure | The open Info screen, or none. |
| Player Component | Is Drawing Line() | Pure | True while a joining piece (a wall, fence or road) is being dragged out in a line. |
| Player Component | Get Line Tiles() | Pure | The tiles the line would lay now, from where it started. |
| Player Component | Begin Line() | Call | Starts a line of the joining piece in hand where it is; it then runs to wherever the piece goes. A press on the grid does this for a joining piece. |
| Player Component | Confirm Line() | Call | Builds the line: every tile it may go on (your Rules are asked for each), as one undo step. The piece stays in hand for the next line. Returns how many were placed. |
| Player Component | Cancel Line() | Call | Drops the line, keeping the piece in hand. |
| Player Component | Flip Line Corner() | Call | Turns the line's corner the other way (along Y first, or X first). R does this while drawing a line. |
| Player Component | Get Hold Progress Widget() | Pure | The ring filling while a building is pressed and held, or none. |
| Player Component | Is Hand Put Down() | Pure | True while the building in hand is put down on the grid but not yet placed (waiting for Place or Cancel). |
| Player Component | Get Hand Widget() | Pure | The ring or confirm buttons under a building put down, or none. |
| Player Component | Remove Held() | Call | Removes the building being moved (the hold ring's Remove), if your Rules allow it. |
| Player Component | Get Build Camera() | Pure | The build camera, once it has been used; it is kept between build sessions so it stays where it was. |
| Player Component | Is Build Camera Active() | Pure | True while the player looks through the build camera (see the Base's Camera Mode). |
| Player Component | Focus On(World Location) | Call | Asks the view to move to a world location. The build camera glides there when it is in use; Focus Requested fires either way, so your own camera can follow when Camera Mode is Never. |
| Player Component | Set Camera Profile(Profile, 0.5f) | Call | Switches the Base's camera profile, blending the build camera to it over BlendTime seconds. |
| Player Component | Is Using Gamepad() | Pure | True while the player uses a gamepad: placing and removing aim at the middle of the screen, and the build menu shows a highlight. It follows the last device used. |
| Player Component | Is Using Touch() | Pure | True while the player uses touch: a finger aims, two fingers move the camera (pinch, twist, drag), new buildings wait for a confirming tap (Base: Confirm Placement: Touch) and the build UI is finger-sized (UI Style: Touch UI Scale). It follows the last device used. |
| Player Component | Move Highlight(Direction) | Call | Moves the gamepad highlight to the nearest button that way on screen (X right, Y up). The d-pad calls it. |
| Player Component | Set Highlighted Button(Button) | Call | Puts the gamepad highlight on a button, or clears it (none). A presses the highlighted button. |
| Player Component | Get Highlighted Button() | Pure | The button the gamepad highlight is on, or none. |
| Player Component | Get Reticle Widget() | Pure | The aiming ring shown with a gamepad, or none. |
| Player Component | Update Placement At(World Location) | Call | Moves the building being positioned so its footprint is centred on a world location. Called every frame from the cursor; call it yourself to drive placement from your own input. |

## Events

| Of | Event | When |
|---|---|---|
| Player Component | On History Changed | Broadcast whenever Can Undo or Can Redo may have changed, to refresh your own buttons. |
| Player Component | On Selection Changed | The selection changed; an empty Placed means nothing is selected. |
| Player Component | On Building Tapped | A building was clicked (tapped) outside build mode, for your own info or interaction. The click still reaches your game as well. |
| Player Component | On Action Chosen | One of the selected building's own Actions was chosen. |
| Player Component | On Info Requested | A building's Info button was pressed and it has no Info screen of its own: show your own information, or let the description show over its buttons as it does by default. |
| Player Component | On Build Mode Changed | Build mode was entered or left. |
| Player Component | On Focus Requested | Focus On was called: where the view should go. Bind it to move your own camera. |
