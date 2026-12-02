# QuickBuilder Rules

Your game's decisions while players build. Override these in a Blueprint child.

## Blueprint functions

| Of | Function | Kind | What it does |
|---|---|---|---|
| Rules | Can Place(Building, Tile, Rotation, From Undo) | Override | May a player place this building here? Asked while they position it: false shows every tile red and placing is refused. The area is already known to be on the grid and free. bFromUndo is true when an undo would place it back. |
| Rules | Can Remove(Placed) | Override | May a player remove this building? Asked in remove mode, for obstacles too (for example: only if they can pay to clear the rock). The building's own Can Remove setting is checked first. |
| Rules | Get Available Count(Building) | Override | How many more of this building the player may place, for the count on its build-menu entry; -1 means no limit (no count shown). At 0 the entry greys out and placing is refused. The default is the Base's Build Limits (stage allowance plus extras, minus those standing); override it to count your own way. |
| Rules | Get Catalog Label(Building) | Override | An extra line on the building's build-menu entry, for example "100 gold" or "Wall x 250". Empty by default. |
| Rules | Get Unavailable Reason(Building) | Override | Why a player can't build (more of) this building now, shown for a moment when they choose its greyed-out build-menu entry. The default reads the Base's Build Limits: "Upgrade Village Hall to level 2 to unlock" (or "... to build more"), named after its Level Building, else "Reach Base Level 2 to unlock"; and "You have built the max number of this item" when no later level allows more. Override it to say your own reason (for example "Not enough gold"); return empty to show nothing. |
| Rules | Can Start Upgrade(Placed) | Override | May a player start upgrading this building to its next level? Take the cost here (or refuse when they can't pay, or the level is locked). Asked once per piece for a whole line of wall. QuickBuilder has already checked that a next level exists and that it isn't upgrading. |
| Rules | Can Finish Upgrade Now(Placed) | Override | May a player finish this building's upgrade now, without waiting? Take the cost here (gems, say). |
| Rules | Get Upgrade Label(Placed) | Override | What upgrading this building costs, for the upgrade confirmation, such as "500 gold". Empty shows no cost line. |
| Rules | Get Current Time() | Override | The time upgrade timers are measured by, in UTC. The default is this device's clock; return your server's time to stop players winding their clock forward. |
| Rules | Get Base() | Pure | The Base these rules answer for. |
