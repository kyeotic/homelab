# Home Assistant

## Living room AV

Sources (Apple TV, Steam Machine) → Denon AVR-X1700H → Hue Sync Box → LG TV.

| Device        | IP             | Notes                                                         |
| ------------- | -------------- | ------------------------------------------------------------- |
| Denon         | 192.168.0.124  | "Home Theater". Not in Home Assistant. Steam Machine = AUX1    |
| Hue Sync Box  | DHCP           | `huesyncbox` custom integration (installed by the compose file). It finds the box over zeroconf and follows address changes, so no reservation is needed |
| LG TV         | 192.168.20.93  | Separate VLAN. `media_player.living_room_tv`                   |
| Steam Machine | 192.168.0.104  | `steamdeck.local`                                              |

### Cabling

The eARC path has to run end to end, or nothing tells the Denon to turn on:

- Denon HDMI out → Sync Box **HDMI4** (its eARC input, named "eArc" in the Hue app)
- Sync Box HDMI out → TV **HDMI2** (the TV's eARC port)

Sync Box HDMI1 is empty.

### Device settings

These live on the devices, so redo them after a factory reset or replacement.

**Denon** (Setup → Video → HDMI Setup):

| Setting            | Value            |
| ------------------ | ---------------- |
| HDMI Audio Out     | AVR              |
| HDMI PassThrough   | On               |
| Pass Source        | Apple TV         |
| RC Select          | Power On+Source  |
| HDMI Control       | On               |
| ARC                | On               |
| TV Audio Switching | **Off**          |
| Pow. Off Control   | All              |

TV Audio Switching is the key one. When it's On, the TV uses CEC to switch the Denon to its TV input. That input has no video, so the Sync Box loses its signal and stops syncing, and the screen goes black.

**LG TV:** Sound Out = HDMI eARC device. This also means the TV speakers are never used.

**Hue Sync Box** (Hue app): input HDMI4, automatic input switching off.

**Steam Machine:** all HDMI-CEC options on, including waking the TV on resume. Its CEC wakes the TV but doesn't ask the receiver to turn on. The Denon turns on because the TV asks its eARC sound system to.

### Automations

**"Living Room: TV follows Sync Box power"** (`automation.living_room_tv_off_when_sync_box_turns_off`; the entity ID kept an old name). It works for any source:

- **Sync Box turns on and the TV isn't on:** press `button.wake_on_lan_08_27_a8_1b_20_3a`.
  - About 6–7 minutes after it's turned off, the TV goes into deep standby. Home Assistant then shows it as `unavailable`, and CEC no longer wakes it, but Wake-on-LAN does.
  - If the TV went off recently, CEC wakes it first and this step is skipped.
- **Sync Box turns off and the TV is on:** turn the TV off right away. The Sync Box goes to standby as soon as video stops. Without this the TV would sit on "No Signal".

`automation.living_room_sync_box_follows_apple_tv_power` is the old Apple TV–specific version. It's disabled.

The automations and integration setup live in Home Assistant's config (`/mnt/app_config/homeassistant`), not in this repo. They come back with the restic restore.

### Troubleshooting

- **Is the Denon on?** Video on the TV doesn't tell you. In standby the Denon still passes video through, with sound coming from nowhere or the TV. Check its state:
  - `curl http://192.168.0.124:8080/goform/formMainZone_MainZoneXmlStatusLite.xml`
  - Or telnet to port 23 and send `PW?` (power), `SI?` (input) or `MS?` (sound mode). The connection also pushes live events.
- **Sync Box cutting out:** watch `sensor.sync_box_hdmi4_status`.
  - `linked` means video, `plugged` means connected with no signal, `unplugged` means nothing is connected.
  - One or two drops in the first ~15 s after a wake are normal HDMI handshakes.
  - Repeated drops after that point at the Denon switching inputs (check TV Audio Switching).
  - `unplugged` means the box is set to the wrong input.
