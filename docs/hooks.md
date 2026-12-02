# Blueprint hooks

QuickBuilder builds; your game decides what building means. Everything your game owns (money, limits, timers,
saving, its own buttons and screens) plugs in through the **Rules** object, events and Blueprint functions below.
Each comes with a worked example. *(Full version)* marks hooks that are not in QuickBuilder Lite.

Where things live: **Rules** is your Blueprint child of QuickBuilder Rules, set as the Base's Rules Class. The
**Base** is the QuickBuilder Base actor in your level. The **QuickBuilder Player** is the component QuickBuilder adds
to the player controller (Get Component by Class on your player controller).

## Costs, resources and refunds

**Hooks:** Rules **Can Place** (Building, Tile, Rotation, From Undo); Base **On Building Placed** and **On Building
Removed** (Placed, From Undo).

**Example: gold that pays for buildings and comes back on undo.**

1. Make a Blueprint child of QuickBuilder Building, **BP_MyBuilding**, with an integer **Cost**, and make your
   building assets from it.
2. In your Rules, override **Can Place**: cast Building to BP_MyBuilding and return *Gold >= Cost* (return true when
   the Base's **Count Stored** for it is above 0: a stored one is already paid for).
3. Bind the Base's **On Building Placed**: subtract the Cost. Bind **On Building Removed**: if **From Undo** is set,
   add the Cost back (the player took back a placement); otherwise do what your game does for demolishing.

## How many of each building

**Hooks:** the **Build Limits** asset; Rules **Get Available Count** and **Get Catalog Label** *(full version)*;
Base **Set Base Level** and **Add Extra Buildings**.

**Example: a reward of two extra walls.** When the player finishes a quest, call the Base's **Add Extra Buildings**
(your wall, 2). The build menu's count goes up at once, and **On Build Limits Changed** fires. Save **Get Extra
Buildings** with your game and add them back the same way on load.

**Example: limits from your own data.** Override **Get Available Count** in your Rules and return how many more the
player may build (-1 for no limit); **Get Catalog Label** can say why on the entry ("Needs a Forge"), and **Get
Unavailable Reason** what a tap on the faded entry says.

## Upgrades: cost and gates *(full version)*

**Hooks:** Rules **Can Start Upgrade**, **Can Finish Upgrade Now**, **Get Upgrade Label**; Base **On Upgrade
Finished**, **On Upgrade Cancelled**, **On Construction Finished**.

**Example: upgrades cost gold, and level 3 needs the Village Hall at level 3.**

1. **Get Upgrade Label**: return the price of the next level as text ("500 gold"); it shows in the upgrade question.
2. **Can Start Upgrade**: return false when *Gold < price*, or when the building's next level (*Level + 2*, as Level
   counts from 0) is above the Base's **Get Base Level**. Otherwise subtract the price and return true.
3. **On Upgrade Cancelled**: give the price back.

See also [only so many builders](guide/rules-your-games-decisions.md#example-only-so-many-builders).

## Server time for timers *(full version)*

**Hook:** Rules **Get Current Time**.

**Example: timers your players can't skip by changing their clock.** Override Get Current Time and return your
server's time in UTC (fetch it when the game starts, then add the seconds played since). Upgrade and build timers
are measured by it everywhere; call the Base's **Update Upgrades** after it jumps.

## Building states and effects *(full version)*

**Hooks:** Base **Add Building Tag**, **Remove Building Tag**, **Get Buildings With Tag**, **On Building Tags
Changed**; Building Actor **On Tags Changed**, **On Level Changed**.

**Example: smoke while a building is damaged.**

1. Make a Blueprint child of QuickBuilder Building Actor with a smoke Niagara component, deactivated, and set it as
   the building's **Advanced > Actor Class**.
2. In its **On Tags Changed**, activate the smoke if the building has *State.Damaged*, else deactivate it.
3. When your game damages a building, call the Base's **Add Building Tag** (its Id, State.Damaged); when repaired,
   **Remove Building Tag**. Tags are saved with layouts.

## Your own buttons on buildings *(full version)*

**Hooks:** the Building asset's **Actions**; QuickBuilder Player **On Action Chosen** (Placed, Action Id).

**Example: a Collect button.** On your farm's Building asset, add an Action with Id *Collect*, Label *Collect* and an
icon. Bind the QuickBuilder Player's **On Action Chosen**: when Action Id is *Collect*, give the player the farm's
produce. The button sits with Move and Rotate when the farm is selected, and on the gamepad's d-pad like the others.

## Your own data on buildings

**Hooks:** the Building asset is Blueprint-subclassable; Gameplay Tags on placed buildings *(full version)*.

**Example:** BP_MyBuilding (above) with Cost, Hit Points and Production Rate. Every placed building's **Building** is
your asset: cast it to read them. Per-copy data (this farm's stored wheat) belongs in your game, keyed by the placed
building's **Id**, which never changes.

## Saving the base *(full version)*

**Hooks:** Base **Get Layout**, **Load Layout**, **Layout To Json**, **Layout From Json**; layout slots' **On Loadout
Saved** and **Set Loadout Json**.

**Example: save the base with your save game.** When you save, call **Layout To Json** (Get Layout) and store the text
in your SaveGame object. When you load, **Layout From Json** and then **Load Layout**. Upgrades that finished while the
game was closed finish as it loads.

**Example: players' layout slots on your server.** Switch off the Base's **Save Loadouts Locally**, bind **On Loadout
Saved** and send the slot's text to your server; when the game starts, hand each slot back with **Set Loadout Json**.

## Your own camera

**Hooks:** Base **Camera Mode** *Never (Own Camera)*; QuickBuilder Player **On Focus Requested** *(full version)*.

**Example: a third-person character who builds.** Set Camera Mode to Never: building aims through your character's
camera. Bind On Focus Requested to turn your camera towards the location QuickBuilder asks for (a selected building).

## Clearing obstacles

**Hooks:** the Building's **Is Obstacle**; Rules **Can Remove**.

**Example: pay 50 gold to clear a tree.** Place trees with the Base's Starting Layout (Is Obstacle on). In your Rules'
**Can Remove**, if the building is an obstacle return *Gold >= 50*; in On Building Removed, subtract the 50. The demo
village's trees and rocks are obstacles.

## Taps outside build mode *(full version)*

**Hook:** QuickBuilder Player **On Building Tapped** (Placed).

**Example: an info popup while playing.** Bind On Building Tapped and open your own popup about the building (its
production, its owner). Your game still gets the click as usual.

## Bases on other maps *(full version)*

**Hooks:** layouts are plain data; **Load Layout** on any Base.

**Example: visit a friend's base.** Fetch your friend's layout text from your server, **Layout From Json**, and **Load
Layout** on a Base in a visiting level. Set that Base's Rules to refuse everything (Can Place and Can Remove false) so
the visitor can look but not build.

## Events at a glance

The full list of events, with when each fires, is in [Events](guide/events.md).
