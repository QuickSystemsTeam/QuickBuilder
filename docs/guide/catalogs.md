# Catalogs


A **QuickBuilder Catalog** data asset lists the buildings a build menu offers, in order. The menu groups them under
each building's Category, in the order the categories first appear, so you order categories by ordering the list.
Obstacles in a catalog are left out of the menu.

Swap a Base's catalog while the game runs with **Set Catalog** (for example when the player reaches a new era); an
open build menu updates at once.

### Build Limits: level progression *(full version)*

A catalog says *what* can be built; a **QuickBuilder Build Limits** data asset says *how many*, and how that grows as
players progress through **Base Levels** (like a town hall's levels). Set it as the Base's **Build Limits**
(Buildings); leave that empty and players can build as many as they like.

It is a list of **Levels**: Base Level 1 first, where players start. In each, **Allowed** is a list of rows: pick a
building on the left, type how many may stand on the base on the right. List a building only where its number
changes: it keeps that number at later levels, so you write each number once, where it goes up. 0 means *not yet*:
the build menu shows the entry faded with a lock. A building no level lists has no limit. Levels are named "Base
Level 1", "Base Level 2"... for you; rename one ("Village", "Castle") and the messages below use that name.

The menu shows how many the player can put down on the left of each entry ("x3", counting any in Storage, which go
down first). At x0 the entry fades and placing is refused. Storing one doesn't give it back (the player still owns
it); demolishing one does.

**Why not?** Choosing a faded entry (click, tap or the gamepad's A) places nothing: it plays the refuse sound and a
short message floats beside the entry for a moment, written for you from the Build Limits:

| The entry | The message |
|---|---|
| Locked, with a Level Building | "Upgrade Village Hall to level 2 to unlock" ("Build Village Hall and upgrade it to level 2 to unlock" while the player has none) |
| All built, and a later level allows more | "Upgrade Village Hall to level 3 to build more" |
| Locked or all built, no Level Building (or the level is past its last level) | "Reach Base Level 2 to unlock", "Reach Base Level 3 to build more", with your level names |
| All built, and no level allows more | "You have built the max number of this item" |

![The locked Wall entry chosen: "Upgrade Village Hall to level 2 to unlock" floats beside it](../images/locked-entry.jpg)

To say something else (your game's own reason, "Not enough gold", or nothing), override the Rules' **Get Unavailable
Reason**; return empty for no message. To show it your own way, implement **On Unavailable Chosen** in a Blueprint
child of the build menu (see [Restyling the build UI](../guide/restyling-the-build-ui.md)).

**A town hall.** Pick a building as the Build Limits' **Level Building** and its level *is* the Base Level: the
player's highest one sets it (its level 1 is Base Level 1), so upgrading it unlocks the next Base Level, with nothing
to call. The demo's **Village Hall** does this. To make other buildings' upgrades wait for it too, see *Example:
upgrades that wait for the Village Hall* in section 7.

Without a Level Building, your game moves players on: **Set Base Level** (when a quest is done, an XP level is
reached; the Base's **Base Level** sets where play starts) and **Add Extra Buildings** (a reward or a purchase: two
more walls on top of the level's number). Both update an open build menu at once and fire **On Build Limits
Changed**. **Get Base Level**, **Get Buildings Left**, **Get Building Limit**, **Count Placed** and **Is Building
Locked** answer from code. Save the Base Level and the extras with the rest of your game (Get Extra Buildings; Add
Extra Buildings puts extras back on load).

The demo's **DA_QBDemo_BuildLimits** is led by the Village Hall (4 x 4, three levels): Base Level 1 allows one hall,
two cottages, one windmill, 16 path pieces and no walls; Base Level 2 four cottages, two windmills, 20 wall pieces and
30 path pieces; Base Level 3 six cottages, three windmills, 40 wall pieces and 60 path pieces.

For a rule of your own (gold, a research tree), override the Rules' **Get Available Count**: its default answer is
the Build Limits'.

