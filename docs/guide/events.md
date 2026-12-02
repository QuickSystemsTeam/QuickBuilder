# Events


| Event | On | When |
|---|---|---|
| On Building Placed (Placed, From Undo) | Base | A building was placed |
| On Building Removed (Placed, From Undo) | Base | A building was removed |
| On Building Moved (Placed, Old Tile, Old Rotation, From Undo) *(full version)* | Base | A building was moved or rotated |
| On Build Mode Changed (In Build Mode) | QuickBuilder Player | Build mode started or ended |
| On Focus Requested (World Location) *(full version)* | QuickBuilder Player | Focus On was called: where the view should go |
| On Selection Changed (Placed) *(full version)* | QuickBuilder Player | A building was selected; Placed is empty when nothing is |
| On Building Tapped (Placed) *(full version)* | QuickBuilder Player | A building was clicked outside build mode |
| On Action Chosen (Placed, Action Id) *(full version)* | QuickBuilder Player | One of the selected building's own Actions was chosen |
| On Info Requested (Placed) *(full version)* | QuickBuilder Player | A building's Info button was pressed and it has no Info screen |
| On History Changed *(full version)* | QuickBuilder Player | Can Undo or Can Redo may have changed |
| On Placed Feel (Impact Delay) *(full version)* | Building Actor | A player put this building down; it touches the ground after Impact Delay |
| On Upgrade Started, On Upgrade Finished, On Upgrade Cancelled (Placed) *(full version)* | Base | An upgrade began, reached its level (also at once, for one with no time), or was stopped (refund here; also a new building's build, with Under Construction set, just before it comes down) |
| On Construction Finished (Placed) *(full version)* | Base | A new building finished building (its first level's Build Time) |
| On Building Level Changed (Placed, Old Level) *(full version)* | Base | A building's level changed, by an upgrade or Set Building Level |
| On Building Tags Changed (Placed, Old Tags) *(full version)* | Base | A building's Gameplay Tags changed |
| On Level Changed, On Tags Changed *(full version)* | Building Actor | The same, for your own effects on the building |
| On Build Limits Changed *(full version)* | Base | Set Base Level or Add Extra Buildings changed what may be built |
| On Loadout Saved (Slot Index, Json) *(full version)* | Base | A player saved a layout slot: store the text if you keep slots yourself |
| On Building Stored, On Building Taken From Storage (Placed, From Undo) *(full version)* | Base | A building went into Storage, or came back out as it was (no charge, no refund) |

**Placed** describes the building on the base: its ID (stays the same for as long as it exists), its Building
asset, its Tile and its Rotation, and *(full version)* its Level, Tags, upgrade start and end times, and Under
Construction (true while a new building is still being built).

