**English** · [Deutsch](de-Aktionen) · [Français](fr-Actions) · [Italiano](it-Azioni) <!-- languages -->

# Actions

All actions of the integration, with their fields. Use them in **Developer tools → Actions**, scripts and automations. Targets can be entities, devices or areas; only zeptrionAir lights and covers are used.

| Action | Targets | Summary |
|---|---|---|
| [`zeptrionair.store_scene`](#store-scene) | lights, covers | store the current state as scene 1–4 |
| [`zeptrionair.recall_scene`](#recall-scene) | lights, covers | recall scene 1–4 |
| [`zeptrionair.move_step`](#move-step) | covers | move a cover for a short time |
| [`zeptrionair.calibrate`](#calibrate) | covers | measure the travel times |
| [`zeptrionair.write_name`](#write-name) | lights, covers | write name and group to the zApp |
| [`zeptrionair.program_smartbutton`](#program-smartbutton) | a zApp | program a Smartbutton |

## Store scene

`zeptrionair.store_scene` stores the current state on the zApp as scene 1–4, like holding a scene key on the wall. The previous content of that scene is replaced. On blinds, see [Store scenes from the top](Scenes#store-scenes-from-the-top).

| Field | Required | Description |
|---|---|---|
| `scene` | yes | scene number 1–4 |

```yaml
action: zeptrionair.store_scene
target:
  entity_id: cover.office_shade
data:
  scene: 1
```

## Recall scene

`zeptrionair.recall_scene` recalls scene 1–4 stored on the zApp. See [Scenes](Scenes).

| Field | Required | Description |
|---|---|---|
| `scene` | yes | scene number 1–4 |

```yaml
action: zeptrionair.recall_scene
target:
  area_id: office
data:
  scene: 2
```

## Move step

`zeptrionair.move_step` moves a cover for a short time, for example to turn the slats of a blind.

| Field | Required | Description |
|---|---|---|
| `direction` | yes | `up` or `down` |
| `duration` | no | milliseconds, 100–32000. Default: the cover's *Step duration* option (250 ms) |

```yaml
action: zeptrionair.move_step
target:
  entity_id: cover.office_blinds
data:
  direction: down
  duration: 600
```

## Calibrate

`zeptrionair.calibrate` measures both travel times, like the *Calibrate* button: fully up, down and up, then back to the previous position. Stopping or reversing the cover aborts without changes. A notification shows the result. No fields. See [Covers](Covers#1-calibrate-recommended).

```yaml
action: zeptrionair.calibrate
target:
  entity_id: cover.office_shade
```

The action returns at once; the calibration runs in the background. A cover that is moving, or already calibrating or storing a scene, answers with an error.

## Write name

`zeptrionair.write_name` writes a name and a group (room) into the zApp, so the Feller zeptrion app shows the same names as Home Assistant.

| Field | Required | Description |
|---|---|---|
| `name` | no | name to write. Default: the name of the channel's device in Home Assistant |
| `group` | no | group (room) to write. Default: the area of the device |

Each is at most 32 bytes; longer texts are cut. Accented letters take 2 bytes.

```yaml
action: zeptrionair.write_name
target:
  entity_id: cover.office_shade
```

## Program Smartbutton

`zeptrionair.program_smartbutton` programs a Smartbutton of a zApp. **The button's previous programme is replaced and can't be read back.** See [Smartbuttons](Smartbuttons) for the procedure.

| Field | Required | Description |
|---|---|---|
| `device_id` | yes | the zApp (hub device) whose Smartbutton is programmed |
| `commands` | no* | list of `{entity_id, command}` for lights and covers of any zApp. Commands: `on`, `off`, `toggle`, `stop`, `open`, `close`, `recall_s1`–`recall_s4`, `dim_up`, `dim_down`, `move_open`, `move_close`, and timed ones like `move_close_5000` |
| `requests` | no* | raw requests in the Feller format (`req`, `loc`, `pth`, `bdy`, `typ`, `hdr`, `prt`) |
| `wait` | no | seconds to press the Smartbutton, 10–120 (default 60) |

\* At least one command or request. The whole programme is at most 730 bytes.

```yaml
action: zeptrionair.program_smartbutton
data:
  device_id: 0123456789abcdef0123456789abcdef
  commands:
    - entity_id: cover.office_shade
      command: recall_s1
    - entity_id: light.terrace
      command: toggle
```

## Standard actions

The usual Home Assistant actions work too: `light.turn_on` / `turn_off` / `toggle` (with `brightness` for dimmers), `cover.open_cover` / `close_cover` / `stop_cover` / `set_cover_position`, and the tilt actions for covers with a [tilt time](Slats).
