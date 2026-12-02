# Rules: your game's decisions


QuickBuilder never decides what things cost or how many a player may build: your game does, through a **Rules**
object. Make a Blueprint child of **QuickBuilder Rules**, override the functions you need, and set it as the Base's
**Rules Class**. Rules are asked about player actions in build mode; Base functions you call yourself (Place
Building, Remove Building) don't ask them, because your own code is already in charge.

| Function | Asked when | Default |
|---|---|---|
| Can Place (Building, Tile, Rotation, From Undo) | A player positions a building. False shows every tile red and placing is refused | true |
| Can Remove (Placed) | A player removes a building or clears an obstacle | true |
| Get Available Count (Building) *(full version)* | The build menu shows how many are left; at 0 the entry fades and placing is refused. -1 means no limit | the Base's Build Limits (-1 without) |
| Get Catalog Label (Building) *(full version)* | An extra line on the build-menu entry, such as "100 gold" | empty |
| Get Unavailable Reason (Building) *(full version)* | A player chooses a faded entry: the message shown beside it. Empty shows none | written from the Build Limits (see [Build Limits](../guide/catalogs.md#build-limits-level-progression-full-version)) |
| Can Start Upgrade (Placed) *(full version)* | A player starts an upgrade (once per piece for a wall's row): take the cost here | true |
| Can Finish Upgrade Now (Placed) *(full version)* | A player presses Finish on an upgrading building: take the cost here | true |
| Get Upgrade Label (Placed) *(full version)* | The upgrade question's cost line, such as "500 gold" | empty |
| Get Current Time *(full version)* | Upgrade timers are measured, in UTC | the device's clock |

Get Base inside your Rules returns the Base they answer for.

### Example: buildings that cost gold

1. Make a Blueprint child of QuickBuilder Building called **BP_MyBuilding** with an integer **Cost**; make your
   building assets from it.
2. Make a Blueprint child of QuickBuilder Rules called **BP_MyRules**. Override **Can Place**: cast Building to
   BP_MyBuilding and return *your gold >= Cost*, or true when the Base's **Count Stored** for it is above 0 (a stored
   one goes down first, already paid for).
3. On the Base, set **Rules Class** to BP_MyRules. In your level or game mode, bind the Base's **On Building Placed**
   event and subtract the building's Cost from the player's gold; bind **On Building Removed** to refund it.

### Example: pay to clear a rock

Make a rock building with **Is Obstacle** on and place it with the Base's **Starting Layout**. In your Rules,
override **Can Remove**: if the placed building is an obstacle, return *your gold >= 50*; in On Building Removed,
subtract the 50.

### Example: upgrades that wait for the Village Hall

The demo's Build Limits make the Village Hall the Level Building, so its level is the Base Level. To let a windmill
reach level 2 only once the hall is level 2 (and level 3 once it is level 3):

1. In your Rules Blueprint, override **Can Start Upgrade**. Placed's **Level** counts from 0, so the level it is
   upgrading *to* is *Level + 2*.
2. If Placed's Building is your windmill, return *Level + 2 <= Get Base* > **Get Base Level**; otherwise return true
   (or your cost check, as above).
3. Optional: override **Get Upgrade Label** to tell the player why, such as *"Needs Village Hall level 3"* when the
   same test fails. It shows in the upgrade question.

Refused, the upgrade question's Upgrade gives the refuse shake and sound, and nothing is spent. With no Level
Building, the same works off the Base Level your game sets (Set Base Level), or off any building's level: find it
with the Base's **Get Placed Buildings**.

### Example: only so many builders

Many base-builders let only so many buildings build or upgrade at once (one per builder). QuickBuilder has no
builders of its own; your Rules decide, in a few nodes:

1. In your Rules Blueprint, add a function **Count Busy**: loop over **Get Base** > **Get Placed Buildings**, and add 1
   for each whose **Get Upgrade Time Left** (on the Base, with its Id) is above zero. That counts upgrades and new
   buildings still being built alike.
2. Override **Can Start Upgrade**: return *Count Busy < 2* (or your number of builders, from your game's data).
3. If your buildings take time to build (a first level with a Build Time), override **Can Place** too and return
   *Count Busy < 2* for a new building (true when the Base's **Count Stored** for it is above 0: a stored one doesn't
   build again).
4. To tell the player, return *"All builders are busy"* from **Get Upgrade Label** when Count Busy is full; it shows
   in the upgrade question, and the refused Upgrade shakes.

Finish Now and the timers running out free a builder by themselves: the next upgrade is allowed as soon as one ends.

### Example: your own shop

The build menu is one way to start placing; your own screen can be another. A shop that sells a building and lets
the player put it down at once:

1. On your shop's Buy button: take the price, then call the Base's **Add Extra Buildings** (Building, 1) if your
   Build Limits would otherwise stop one more (skip it when the building has no limit).
2. Get the player's **QuickBuilder Player** component (Get Component by Class on the player controller) and call
   **Begin Placing** (Building). It enters build mode if needed and puts the building in hand, exactly as if it had
   been picked from the menu: the player positions it and places it, or cancels.
3. Close your shop screen. If the player cancels, the bought building stays available in the build menu (the extra
   you added still counts), so nothing they paid for is lost.

For a building with no limit, charge on placing instead: leave out step 1's price and take it in **On Building
Placed**, as in *Example: buildings that cost gold*, so cancelling costs nothing.

