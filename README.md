# Smoke Watch Card for Home Assistant

**English** · [Deutsch](README.de.md) · [Changelog](CHANGELOG.md) · [Änderungsprotokoll](CHANGELOG.de.md)

A dashboard card that shows your smoke detectors at a glance: smoke, sensor fault, connection, battery and end of life. If everything is fine it stays quiet; if something is wrong it says what and what to do.

![Smoke Watch card in four styles](docs/screenshots/en/card-styles.png)

## Styles

| Style | Shows | Good for |
|---|---|---|
| `device` | One detector drawn as a device. Ring and LED take the state colour and blink on smoke. Below: one icon each for sensor, connection, battery and lifetime; the battery shows its fill level and the connection its signal bars. | A room view |
| `alert` | One detector as a slim line while all is well; a coloured alert block with your own buttons when not. | Overview pages |
| `summary` | Two or three detectors in one card. The overall state large on top with ring and LED, below one compact line per detector with its icons or its problem. | A floor or an area |
| `rooms` | All detectors in one list. Rooms with a problem are highlighted and list what is wrong. | The main dashboard |

States in order of priority: **smoke** › **sensor fault** › **offline** › **battery low** › **end of life**.

### All states per style

**Device** (`device`): the ring, the LED and the status text take the colour of the most important problem; the icons below show which check it is.

![Style device in every state](docs/screenshots/en/states-device.png)

**Alert first** (`alert`): a slim line while all is well, otherwise a coloured block. The buttons are your own; with `severity` each one appears only in the states it fits.

![Style alert first in every state](docs/screenshots/en/states-alert.png)

**Room list** (`rooms`): the badge in the header counts the detectors with a problem and takes the colour of the worst one. Rooms with a problem list every check that is not fine.

**Summary** (`summary`): the ring, the LED and the status text show the worst state and name the detector that has it; "(+1)" means one more detector has a problem. Lines with a problem are tinted and name it instead of the icons. The lines sit side by side while there is room.

![Style summary: all clear, battery low, smoke, three detectors](docs/screenshots/en/states-summary.png)

![Style room list: all clear, maintenance due, alarm](docs/screenshots/en/states-rooms.png)

## Installation

1. In HACS, add this repository as a custom repository of type **Dashboard**.
2. Install **Smoke Watch Card** and reload the browser.

## Configuration

Add the card from the card picker and pick your smoke entities, or use YAML:

```yaml
type: custom:smoke-watch-card
style: rooms
entities:
  - binary_sensor.hallway_smoke
  - binary_sensor.bedroom_smoke
```

You only give the **smoke entity** of each detector. The card finds battery, connection, fault and end-of-life entities on the same device by itself, as well as a battery percentage and a signal sensor (link quality, RSSI or signal strength) for the icons. The name is the device name; in the summary and the room list a leading "Smoke detector" is left out.

If that does not fit your detectors, set them by hand (`null` switches a check off):

```yaml
entities:
  - entity: binary_sensor.kitchen_smoke
    name: Kitchen
    battery: sensor.kitchen_smoke_battery
    online: binary_sensor.kitchen_smoke_online
    fault: binary_sensor.kitchen_smoke_fault
    end_of_life: null
    battery_level: sensor.kitchen_smoke_battery_percent
    signal: sensor.kitchen_smoke_linkquality
```

| Option | Default | Meaning |
|---|---|---|
| `entities` | – | Smoke entities, as text or with the options above |
| `style` | `device` for one, `summary` for two or three, `rooms` from four detectors | `device`, `alert`, `summary` or `rooms` |
| `title` | Detector / room name | Card title |
| `battery_threshold` | `20` | Below this percentage a battery counts as low (for sensors in %) |

Signal bars: RSSI from -55 dBm upwards gives four bars, then one bar less every 10 dB; a link quality (0-255) from 180, 120, 60 and above 0; a percentage in quarters. Without a signal sensor a connected detector shows all four bars.
| `actions` | – | Buttons in the alert block (style `alert`) |

### Buttons in the alert block

Each button uses a normal Home Assistant action. With `severity` it only appears for certain states (`crit`, `fault`, `off`, `warn`).

```yaml
type: custom:smoke-watch-card
style: alert
entities: [binary_sensor.hallway_smoke]
actions:
  - name: Hallway camera
    tap_action:
      action: navigate
      navigation_path: /lovelace/cameras
  - name: Silence
    severity: crit
    tap_action:
      action: perform-action
      perform_action: button.press
      target:
        entity_id: button.hallway_smoke_silence
```

### What counts as a problem

| Check | Problem when |
|---|---|
| Smoke | the smoke entity is `on` |
| Sensor fault | the fault entity is `on` |
| Connection | the connection entity is `off` or the smoke entity is unavailable |
| Battery | a binary sensor is `on`, a sensor in % is below `battery_threshold`, or the state is `low` |
| End of life | the end-of-life entity is `on` |

> The card shows what your detectors report. It does not replace their own alarm.

## Development

`dev/preview.html` shows all four styles with simulated states. Serve the repository folder, for example with `python -m http.server`, and open `/dev/preview.html`.

The README screenshots come from `dev/screenshots.html` and `dev/preview.html`; `python dev/make_screenshots.py` renders them again (needs Chrome or Edge and Pillow).
