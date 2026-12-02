# QuickBuilder Building Actor

The actor shown for each placed building (unless drawn as a batch). Make a Blueprint child for your own behaviour.

## Blueprint functions

| Of | Function | Kind | What it does |
|---|---|---|---|
| Building Actor | Get Base() | Pure | The Base this building stands on. |
| Building Actor | Get Placed Building() | Pure | What, where and how turned this building is. |
| Building Actor | Get Mesh Component() | Pure | The mesh component showing the building (fitted to the footprint; the actor itself stands at the footprint's centre on the ground). |
| Building Actor | On Placed() | Override | Called after the building is placed and shown. Implement it in your Blueprint child for your own behaviour. |
| Building Actor | Get Joins() | Pure | For a joining piece: the sides it shows an arm towards, as bits (1 +X, 2 +Y, 4 -X, 8 -Y). |
| Building Actor | Is Landing() | Pure | True while the landing plays. |
| Building Actor | On Placed Feel(Impact Delay) | Override | Called as a player puts this building down (placed or moved), when the Feel's landing starts. Implement it in your Blueprint child for your own effects or sounds; Impact Delay is how long until it touches the ground. |
| Building Actor | On Level Changed(New Level, Old Level) | Override | Called when the building reaches another level (its mesh has already changed). For your own effects. |
| Building Actor | On Tags Changed(New Tags, Old Tags) | Override | Called when your game changes the building's Gameplay Tags, for example smoke while State.Damaged. |
