# Restyling the build UI


**The UI Style is the one place for the UI's look.** Duplicate **DA_QB_UIStyle_Default** (Plugins > QuickBuilder >
Data > UI), set your copy as the Base's **UI Style**, and change its Text, Panels, UI Buttons (colours, sizes,
captions, and the hold ring), Building Buttons (where a selected building's buttons sit), Gamepad (the aiming ring's
size and colour, the glow, hints, the d-pad outline) and Icons. What isn't UI lives elsewhere on purpose: the base
itself (grid size, tile size, ground, blocked areas) on the Base, and how building feels and behaves (holding,
carrying, landing, effects, sounds) in the Feel. **Show Captions** off gives icon-only buttons (each still names itself in its tooltip). Icons are white on a transparent background; the style tints them. The default font is Nunito (SIL Open
Font License, in the plugin's Licenses folder); the icons and sounds are QuickBuilder's own.

**Change a widget's layout:** every build widget is a C++ class you can restyle by making a Blueprint child and
picking it on the Base. The default look is built in code; your Blueprint child brings its own layout and only needs
widgets with these names:

| Widget | Pick it on the Base as | Names your layout needs | Optional names | Events to implement |
|---|---|---|---|---|
| QuickBuilder Catalog Widget (the build menu) | Widgets > Catalog Widget Class | EntryPanel (any panel; entries go in it) | RemoveButton; *(full version)* UndoButton, RedoButton, RemoveAllButton (Buttons), Message (Text Block: why a faded entry can't be built; shown for a moment, hidden otherwise) | On Removing Changed; *(full version)* On Unavailable Chosen (Building, Reason) |
| QuickBuilder Catalog Entry Widget (one building in the menu) | the catalog widget's **Entry Class** | Button | Label (Text Block, the name), Icon (Image), Info (Text Block, your Rules' label); *(full version)* Count (Text Block, "x3"), Lock (Image, shown while a later Base Level unlocks it) | On Entry Set; *(full version)* On Highlight Changed (the gamepad highlight), On Availability Changed (Available, Locked: fade it your way) |
| QuickBuilder Build Button Widget (the corner buttons) | Widgets > Build Button Widget Class | Button | Label (Text Block), Icon (Image; Build or Done), GridButton, ControlsButton, ResetViewButton; *(full version)* LoadoutsButton | On Build Mode Changed |
| QuickBuilder Controls Widget | Widgets > Controls Widget Class | | RowPanel (any panel; a row per control goes in it) | On Rows Changed (lay the rows out your own way) |
| QuickBuilder Selected Panel Widget *(full version)* | Widgets > Selected Panel Widget Class | | Name, Description (Text Blocks), MoveButton, RotateButton, RemoveButton, InfoButton, UpgradeButton, UpgradeLineButton, FinishNowButton, CancelUpgradeButton, ActionPanel (a panel; Action buttons go in it), DoneHintRow (shown with a gamepad) holding DoneHintBadge and DoneHint (Text Block: the button's name) | On Selection Set |
| QuickBuilder Reticle Widget *(full version)* | Widgets > Reticle Widget Class | | Ring (an Image), Label (a Text Block, the building's name) | On Target Changed |
| QuickBuilder Highlight Widget *(full version)* | Widgets > Highlight Widget Class | | | |
| QuickBuilder Hold Progress Widget *(full version)* | Widgets > Hold Progress Widget Class | | Ring (an Image; its material gets "Progress", 0 to 1) | On Progress Changed |
| QuickBuilder Info Widget *(full version)* | the building's or the Base's Info Widget Class | | Name, Description (Text Blocks), CloseButton | On Show Building |
| QuickBuilder Hold Ring Widget *(full version)* | Widgets > Hold Ring Widget Class | | PlaceButton, RotateButton, RemoveButton, CancelButton; Ring (the buttons' panel) and MouseHint holding MouseHintRow (a panel: each key as a mouse picture or a key cap, and what it does), shown in its place while a mouse carries the building | On Can Place Changed, On Mouse Hints Changed |
| QuickBuilder Confirm Widget *(full version)* | Widgets > Confirm Widget Class | | PlaceButton, RotateButton, CancelButton; Ring, MouseHint, MouseHintRow as for the Hold Ring | On Can Place Changed, On Mouse Hints Changed |
| QuickBuilder Upgrade Bar Widget *(full version)* | Widgets > Upgrade Bar Widget Class | | Bar (Progress Bar), TimeLeftText (Text Block) | On Progress Changed |
| QuickBuilder Upgrade Confirm Widget *(full version)* | Widgets > Upgrade Confirm Widget Class | | Title, Details, Cost (Text Blocks), ConfirmButton, CancelButton, Panel (clicks outside it cancel) | On Show Upgrade |
| QuickBuilder Confirm Dialog Widget *(full version)* | Widgets > Confirm Dialog Widget Class | | Title, Message, ConfirmLabel (Text Blocks), ConfirmButton, CancelButton, Panel | On Ask |
| QuickBuilder Loadouts Widget *(full version)* | Widgets > Loadouts Widget Class | | SlotPanel (a panel; a tile per slot goes in it), CloseButton | On Slots Changed |

Instead of using the names, you can call the widgets' functions from your own buttons: **Choose** on an entry,
**Toggle Removing** on the menu, **Toggle** on the build button, or the QuickBuilder Player's own functions (Toggle
Grid, Toggle Controls, Reset View, Undo, Begin Moving and so on).

### Questions: their words and place *(full version)*

The upgrade question and the yes-or-no questions (Remove All, loading and saving layouts) are widgets like the rest,
with their words and position as settings, so changing them takes no layout work:

1. Make a Blueprint child of **QuickBuilder Upgrade Confirm Widget** or **QuickBuilder Confirm Dialog Widget** and
   open its **Class Defaults**.
2. **Texts:** every line it shows, with names in braces that are filled in for you. The upgrade question has
   {Name} (the building), {Count} (pieces in a row), {From} and {To} (the levels), {Time} and {Cost} (your Rules'
   label); "Upgrade {Name}?" can become "Improve the {Name} for {Cost}?". The dialog has a group per question
   (Remove All, Load Layout, Save Over Layout, Layout Skipped) with {Slot} (the layout's number) and {Buildings} (the
   names that couldn't be built).
3. **Placement:** where the panel sits (Panel Horizontal and Vertical Alignment, and Panel Padding from the screen's
   edges), the Backdrop Color over the rest of the screen, and whether a click outside answers no.
4. Pick your class on the Base (Widgets > Upgrade Confirm Widget Class or Confirm Dialog Widget Class).

For a look of your own, design the Blueprint child's layout in its Designer with the names in the table above; the
Texts are still filled in, and **On Show Upgrade** and **On Ask** (with which question it is) let you fill anything
else. **Confirm** and **Cancel** answer from your own buttons.

