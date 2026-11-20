<!-- languages --> **English** · [Deutsch](de-Storen) · [Français](fr-Stores) · [Italiano](it-Tapparelle)

# Covers

Blinds, shades and awnings are cover entities with **open**, **close** and **stop**. They show *opening* and *closing* live, also when moved from the wall.

## What the zApp reports

A zApp reports a cover only as **motor running** or **motor stopped**, never a position or a direction. Everything else is worked out by the integration:

- **The direction** comes from the command sent by Home Assistant, or from the wall key that was pressed (the integration knows the Smartfront key layout).
- **Open or closed** comes from the end stops (see below).
- **The position** comes from the travel times (see [Position estimation](#position-estimation)).

## Open and closed without any setup

The zApp switches the motor off when the cover reaches an end stop. So a run that nobody stopped (no stop command, no key press, no step, no scene) ended at an end stop:

- a run up that nobody stopped shows **open**;
- a run down that nobody stopped shows **closed**;
- a run stopped in between shows **open** (partly open).

A cover at an end stop can only move away from it. So a run started elsewhere, for example by a Smartbutton on another zApp, still has a known direction when the cover was at an end stop. Otherwise the direction is unknown and the state becomes *unknown* until the next full run.

**Wall keys that move only while held** are supported: releasing the key counts as stopping the cover.

## Position estimation

With position estimation on, the cover shows a position (0 % closed, 100 % open) and accepts **set position**. The position is computed from how long the motor ran and the two travel times: from fully closed to fully open (*up*) and back (*down*). Every run that reaches an end stop resets the position to exactly 0 % or 100 %.

There are three ways to get the travel times:

### 1. Calibrate (recommended)

Press the cover's **Calibrate** button, or call the [`zeptrionair.calibrate`](Actions#calibrate) action. The cover then:

1. drives fully up;
2. drives fully down (measures *down*);
3. drives fully up (measures *up*);
4. returns to where it was, if its position was known.

A notification shows the result, for example *Office Shade calibrated: travel time up 36.4 s, down 35.3 s.* Position estimation turns on. Calibration takes about three full runs. **Don't stop the cover meanwhile:** stopping or reversing it aborts the calibration without changing anything.

### 2. Learn travel times (on by default)

With *Learn travel times* on, every full run from one end stop to the other that nobody stopped updates that direction's time. Position estimation turns on by itself once both times are known, as long as you haven't saved the cover settings with *Estimate position* switched off. You only need to open and close the cover fully once each.

### 3. Type them in

Measure a full run in each direction with a stopwatch, enter both times in the [options](Options#covers) and switch on *Estimate position*. To keep your times, switch off *Learn travel times*: otherwise the next full run replaces them with the measured ones.

## Set position

With a known position, **set position** drives the cover there and stops it. Setting 0 % or 100 % simply closes or opens it, so the cover ends exactly at the end stop.

If the position is unknown (for example right after setup), Home Assistant answers *The current position is unknown. Open or close the cover fully first.* Open or close it once and try again.

## Step buttons

*Step up* and *Step down* move the cover for a short time (the *Step duration* option, default 250 ms). Use them for fine adjustments or to turn slats on blinds without a [tilt time](Slats). The [`zeptrionair.move_step`](Actions#move-step) action does the same with any duration.

## Accuracy

The estimate is good to a few percent with calibrated times. It drifts when the cover is moved by something the integration can't interpret. Every full run to an end stop corrects it.

## Related pages

- [Slats](Slats): tilt controls for blinds.
- [Scenes](Scenes): how scenes on covers work and are followed.
- [Options](Options#covers): all cover settings.
