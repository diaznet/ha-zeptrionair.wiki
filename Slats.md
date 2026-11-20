**English** · [Deutsch](de-Lamellen) · [Français](fr-Lamelles) · [Italiano](it-Lamelle) <!-- languages -->

# Slats

Venetian blinds turn their slats before they start to move: the first part of every run after a change of direction turns the slats, then the blind travels. With a *Slat tilt time*, the integration gives the cover **tilt** controls: open tilt, close tilt, stop and set tilt position (0 % closed, 100 % open).

## Setting it up

1. Find the tilt time: with the blind fully up, press *down* briefly and watch the slats. The tilt time is how long the slats need to turn fully, usually between 1 and 2 seconds. You can also use the *Step down* button with different *Step duration* values to find it.
2. Enter it as **Slat tilt time** in the cover's [options](Options#covers). 0 means "no slats" (the default).
3. Calibrate the cover again (see [Covers](Covers#1-calibrate-recommended)), so the travel times don't include the tilt.

## How it behaves

- Tilting only turns the slats. The position of the blind stays the same.
- After a run up, the slats are open (100 %). After a run down, they are closed (0 %).
- If the angle is unknown, the integration assumes the slats are on the far side of the target. *Open tilt* and *close tilt* then always end fully open or fully closed, and the angle is known from there on.
- Set position accounts for the tilt: a run that changes direction first turns the slats, then travels.

## Without a tilt time

Use the *Step up* / *Step down* buttons or the [`zeptrionair.move_step`](Actions#move-step) action to turn the slats by a short motor run.
