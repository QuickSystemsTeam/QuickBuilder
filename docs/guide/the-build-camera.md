# The build camera


The build camera looks down at the base and pans, zooms and rotates around it, always staying over the grid. Dragging
past the edge stretches a little and springs back; a flicked drag glides to a stop. It only works while it moves, so
an idle base costs nothing.

**Camera Mode** on the Base picks when players see through it:

| Camera Mode | What the player sees |
|---|---|
| Build Mode Only | Their own view (your character or camera) until build mode starts; then the view glides to the build camera, and back when build mode ends. The build camera remembers where it was |
| From Start | The build camera from the moment play starts, in and out of build mode: players look around the base and build when they choose to (the mobile style). Build mode itself still starts with the Build button or key, and the grid shows only in build mode unless Show Grid Outside Build Mode is on |
| Never (Own Camera) | Their own view, always. Building still works: placing aims through whatever camera the player looks through. *(full version)* Bind the QuickBuilder Player's **Focus Requested** event to move your own camera |

*(Full version)* A **QuickBuilder Camera Profile** sets everything about the camera; pick one on the Base, or switch
while playing with the QuickBuilder Player's **Set Camera Profile** (it blends over the time you give). Four ship
with QuickBuilder:

| Preset | Look |
|---|---|
| DA_QB_Camera_Angled | A three-quarter view, the default |
| DA_QB_Camera_Isometric | Orthographic at 30 degrees, turned 45 degrees: the classic isometric look. Turns 90 degrees per press, so the view always stays diagonal |
| DA_QB_Camera_TopDown | Straight down, no turning |
| DA_QB_Camera_Close | Low and near, for small bases and detail; starts at its Distance rather than framing the base |

![The Angled preset](../images/camera-angled.jpg)
![The Isometric preset](../images/camera-isometric.jpg)
![The Top Down preset](../images/camera-top-down.jpg)
![The Close preset](../images/camera-close.jpg)

Make your own with Add > Miscellaneous > Data Asset > **QuickBuilder Camera Profile**:

| Group | Settings |
|---|---|
| View | Pitch (how steeply it looks down), Yaw (which way it faces), Projection (perspective or orthographic), Field Of View |
| Zoom | Frame Base At Start (start just far enough out to show the whole grid on any screen shape; on by default), Distance (where it starts when that is off), Min and Max Distance, Zoom Step (per mouse-wheel step) |
| Pan | Bounds Margin (tiles past the grid's edges), Bounds Softness (how far a drag stretches past them), Key Pan Speed |
| Rotate | Allow Rotate, Rotate Speed, Rotate Step (turn this many degrees per press; 0 turns freely) |
| Motion | Pan Inertia (how long a flick glides), Smoothing (zoom and turning), Blend Time (into and out of build mode), Focus Time |

Distances are in centimetres and suit the default 2 m tiles; with smaller tiles, use smaller distances.
*(Full version)* **Focus On** (QuickBuilder Player) glides the build camera to any location, for example a building
your game wants the player to see.

