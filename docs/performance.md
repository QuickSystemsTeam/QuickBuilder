# Performance

QuickBuilder costs nothing while nothing happens: buildings don't tick, the build camera only works while it moves,
and upgrade timers check four times a second only while something is on a timer.

## Big bases on PC

Measured with UE 5.5 on an Intel Core i9-10850K and an NVIDIA GeForce RTX 5070 Ti, playing in the editor (Development
build). Each base was filled, left to settle, then measured over 180 frames. The editor's own cost is the empty
base's row; what QuickBuilder adds is the difference.

| Base | Buildings | Actors | Game thread | GPU | Drawing a 20-piece wall line |
|---|---|---|---|---|---|
| Empty, 100 x 100 | 0 | 0 | 4.1 ms | 0.8 ms | |
| Walls in batches, 50 x 50 | 850 | 0 | 4.1 ms | 0.8 ms | 4.2 ms |
| Walls in batches, 100 x 100 | 3,300 | 0 | 4.9 ms | 0.9 ms | 4.7 ms |
| Walls in batches, 200 x 200 | 13,400 | 0 | 4.2 ms | 1.4 ms | 4.4 ms |
| Walls in batches, 300 x 300 | 30,000 | 0 | 4.3 ms | 2.4 ms | 4.4 ms |
| Walls as actors, 100 x 100 | 3,300 | 3,300 | 5.6 ms | 1.6 ms | 6.9 ms |
| Windmills (actors), 100 x 100 | 169 | 169 | 5.6 ms | 1.6 ms | |
| Windmills and walls in batches, 100 x 100 | 1,073 | 81 | 5.6 ms | 1.7 ms | 5.6 ms |

- **Pieces in batches cost almost nothing to keep on screen.** 30,000 wall pieces on a 300 x 300 base add no game
  thread time and 1.6 ms of GPU over an empty base.
- **Batches beat actors.** The same 3,300 walls as actors cost 1.5 ms more game thread time and nearly twice the GPU.
  Switch on **Draw As Batch** for any simple piece placed in numbers.
- **Building stays smooth at any size.** A line costs the same at 50 x 50 as at 300 x 300: batches are drawn in
  32 x 32 tile chunks, and only the chunks a change touches are redrawn.

**Largest base tested: 300 x 300 tiles with 30,000 pieces.** Larger grids work the same way, but this is the largest
measured.

## Phones

A scripted run on real Android phones: building the Village Hall, upgrading it, a 20-piece wall line, pinch and twist,
every frame timed. UE 5.5, Development build, on a 30 x 30 base.

| Phone | Android | Average frame | 95th percentile | Slowest | Memory |
|---|---|---|---|---|---|
| Samsung Galaxy S24 | 16 | 16.7 ms (60 fps, the screen's most) | 17.8 ms | 20.8 ms | 657 MB |
| OnePlus Nord CE 3 Lite (mid-range) | 14 | 19.6 ms (51 fps) | 28.0 ms | 58.0 ms | 653 MB |
| Samsung Galaxy A15 (budget) | 14 | 22.6 ms (44 fps) | 27.7 ms | 40.5 ms | 935 MB |

Every check passed on all three. The demo's materials and shadows are the engine's defaults; a game made for budget
phones would lower shadow quality in its own settings.
