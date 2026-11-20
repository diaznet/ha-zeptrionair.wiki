<!-- languages --> **English** · [Deutsch](de-Szenen) · [Français](fr-Scenes) · [Italiano](it-Scene)

# Scenes

Each channel of a zApp keeps **4 scenes**. They are stored on the zApp itself and are the same scenes you store and recall with the scene keys on the wall or in the Feller zeptrion app.

## Recall and store

- **Buttons:** every channel has *Recall scene 1–4* and *Store scene 1–4* buttons. They are disabled by default; enable the ones you need (see [Setup](Setup#devices-and-entities)).
- **Actions:** [`zeptrionair.recall_scene`](Actions#recall-scene) and [`zeptrionair.store_scene`](Actions#store-scene), for lights and covers, also several at once.

**Storing** saves the current state as that scene, like holding a scene key on the wall. It replaces what was stored before.

## Scenes on lights

A light scene is on or off (and the brightness for dimmers). Recalling it switches the light. Home Assistant remembers the brightness of dimmer scenes stored through Home Assistant.

## Scenes on covers

The zApp doesn't store a position. It stores **"the end stop the blind came from, plus the motor time from there"**. This explains how recalls behave:

- **Recalled from that end stop:** one run, straight to the scene.
- **Recalled from anywhere else:** the zApp first drives to that end stop, pauses about half a second, then runs back for the stored time.

So a recall can make the cover run up first and then come down to the scene. That is normal.

### Store scenes from the top

Feller recommends storing a blind scene after driving fully up first, then down to the wanted height. The scene then ends with a run down, which also closes the slats the same way every time.

When you store a scene through Home Assistant on a blind whose position is known and that last came from the bottom, the integration does this for you: it drives fully up, back down to the same height, and then stores the scene. A notification shows the progress.

### Following recalls

With [position estimation](Covers#position-estimation) on:

- **Scenes stored through Home Assistant** are remembered (attribute `scene_1` … `scene_4`, e.g. `up + 13.9 s`). Their recall is followed exactly, both runs, and the cover ends at the stored position.
- **Scenes recalled elsewhere** (wall key, app, another zApp) are followed when the first run can be recognised by its duration (it reached an end stop). The second run is then tracked like any other run.
- **Scenes stored elsewhere** aren't known to Home Assistant. Their recall is tracked run by run; if a run can't be interpreted, the position becomes unknown until the next full run.

## Examples

```yaml
action: zeptrionair.store_scene
target:
  entity_id: cover.office_shade
data:
  scene: 1
```

```yaml
action: zeptrionair.recall_scene
target:
  entity_id:
    - cover.office_shade
    - light.office_ceiling
data:
  scene: 2
```

More in [Automation examples](Automation-examples).
