# Catalog and Build Limits

What a build menu offers, and how many of each.

## Settings

| Of | Category | Setting | What it does | Default |
|---|---|---|---|---|
| Catalog | Catalog | Buildings | The buildings players can place, in build-menu order. |  |
| Build Limits | Build Limits | Level Building | The building whose level is the Base Level, like a town hall: the player's highest one (on the base or in Storage) sets it, its level 1 being Base Level 1, so upgrading it unlocks the next Base Level. Empty: your game calls Set Base Level itself. |  |
| Build Limits | Build Limits | Levels | Base Level 1 first: where players start. |  |
| Base Level | QuickBuilder | Name | What players see on locked entries: "Unlocks at Base Level 2". Filled in as "Base Level N" for you; rename it ("Village", "Castle") if your game calls its levels something else. |  |
| Base Level | QuickBuilder | Allowed | Pick a building on the left, how many may stand on the base from this level on the right. List a building only where its number changes: it keeps it at later levels. 0 keeps it locked. |  |

## Blueprint functions

| Of | Function | Kind | What it does |
|---|---|---|---|
| Build Limits | Get Allowed(Building, Base Level) | Pure | How many of a building Base Level (from 1) allows: -1 when no level lists it (no limit), 0 while it is locked. |
| Build Limits | Get Unlock Level(Building) | Pure | The first Base Level (from 1) that allows at least one, or 0 if none does. |
| Build Limits | Get Next Increase Level(Building, Base Level) | Pure | The first Base Level after BaseLevel that allows more of a building than BaseLevel does, or 0 if none. |
| Build Limits | Get Level Name(Base Level) | Pure | A Base Level's name (from 1) as players see it: its Name, or "Base Level 3". |
