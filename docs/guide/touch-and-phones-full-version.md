# Touch and phones *(full version)*


QuickBuilder switches to touch on the first touch, and back on the next mouse or gamepad input:

| Gesture | Does |
|---|---|
| Tap a building | Selects it |
| Hold a building | Lifts it to move it |
| Tap a menu entry | Puts the building down in the middle of the view with its Confirm buttons; drag it with a finger (or tap where it should go), then tap **Place** to build |
| Drag along the ground with a wall | Draws a line of wall |
| Drag the ground | Moves the view |
| Pinch | Zooms, about the point between the fingers |
| Twist two fingers | Rotates the camera (in Rotate Steps when the camera profile has them) |
| Two fingers moving together | Moves the view |

While touching, the build UI grows by the UI Style's **Touch UI Scale** (1.5), each panel about where it sits, so
buttons are finger-sized on a phone; the Controls panel lists the gestures; there is no cursor. **Confirm Placement:
Touch** (Base, advanced) is on by default; off, a building is built where the finger lifts. The first finger is
mapped like the left mouse button (Touch1 on Select and Tap, in IMC_QB_Build and IMC_QB_Toggle); pinch, twist and
two-finger drag are read by the QuickBuilder Player itself.

For your own project: set the landscape orientations in Project Settings > Platforms > iOS and Android, and your app's
identifier. The demo level (Plugins > QuickBuilder > Maps > LV_QBDemo_Village) plays on a phone as it is.

