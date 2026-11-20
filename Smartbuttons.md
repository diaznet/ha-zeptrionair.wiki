<!-- languages --> **English** · [Deutsch](de-Smartbuttons) · [Français](fr-Smartbuttons) · [Italiano](it-Smartbutton)

# Smartbuttons

A **Smartbutton** is a key on a Smartfront that sends HTTP requests to other zApps (or other devices) when pressed. It works directly between the devices, also when Home Assistant is down. The integration can program Smartbuttons, like the Feller zeptrion app does.

> **Not yet verified on real hardware.** The programming follows Feller's documented API and is tested against a simulated device. Reports are welcome.

> ⚠️ **Programming replaces the button's previous programme.** The zApp can't give the old programme back, so it can't be restored. Only program a Smartbutton you're ready to overwrite.

Every Smartbutton also has a *Smartbutton N* event entity, so you can use it in automations without programming it at all. See [Keys, events and LEDs](Keys-events-and-LEDs).

## Programming a Smartbutton

1. Call the [`zeptrionair.program_smartbutton`](Actions#program-smartbutton) action (**Developer tools → Actions**, or a script). Choose the **zApp** that has the Smartbutton, and list the commands.
2. The integration checks the programme first. If something is wrong (unknown entity, invalid command, too long), it stops with an error and nothing blinks.
3. A notification says *Press the blinking Smartbutton on … within 60 s.* The Smartbuttons of that zApp blink.
4. Press the Smartbutton to program.
5. A notification confirms: *Smartbutton on … programmed (N request(s)).* If no Smartbutton was pressed in time, nothing is changed.

The zApp you choose is the **zApp device** (the hub), not a channel device. Its front must support Smartbuttons; otherwise the action answers *This zApp's front cannot program Smartbuttons.*

## Commands

Each command is a light or cover of **any** zApp in Home Assistant, plus what to send to it:

| Command | Does |
|---|---|
| `on`, `off`, `toggle` | switch a light |
| `open`, `close`, `stop` | move or stop a cover |
| `recall_s1` … `recall_s4` | recall a scene |
| `dim_up`, `dim_down` | dim a dimmer |
| `move_open`, `move_close` | start moving a cover |
| `move_open_5000`, `move_close_5000` | move a cover for the given milliseconds |

```yaml
action: zeptrionair.program_smartbutton
data:
  device_id: 0123456789abcdef0123456789abcdef  # the zApp with the Smartbutton
  commands:
    - entity_id: cover.office_shade
      command: recall_s1
    - entity_id: light.terrace
      command: toggle
  wait: 60
```

To find the `device_id` in YAML mode: select the zApp in the UI editor first, then switch to YAML.

## Raw requests

For other devices, add `requests` in the Feller format. Each request has the fields `req` (method), `loc` (host), `pth` (path), and optionally `bdy` (body), `typ` (content type), `hdr` (headers) and `prt` (port):

```yaml
  requests:
    - req: GET
      loc: 192.168.1.20
      pth: /api/scene/1
```

## Size limit

A zApp accepts at most **730 bytes** per Smartbutton programme. About 150 bytes are fixed. Each command for a zApp not yet in the programme adds about 50 bytes, and each further command for the same zApp about 25 bytes. So roughly 10 commands for 10 different zApps fit, or about 20 for channels of the same zApp. The integration checks the size before anything blinks: *The programme is N bytes; the zApp accepts at most 730. Use fewer commands.*
