# Maison Liquid

A full-screen "liquid glass" dashboard card for Home Assistant. One JavaScript file, no external code.

> Interface in **English** and **French**: the card follows the language of your Home Assistant profile (English for every other language).

![Desktop](docs/desktop.png)

| Room | Phone |
|---|---|
| ![Room](docs/room.png) | <img src="docs/phone.png" width="260" alt="Phone"> |

## Features
- Up to 4 cameras, single view or 2x2 grid
- Rooms built from your Home Assistant areas
- Coloured brightness sliders for lights
- 15 colour styles, plus automatic by time of day
- Colour 3D icons built in (Microsoft Fluent Emoji)
- Optional flat icon styles, see [Icons](#icons)
- Layouts for desktop, tablet and phone
- English and French, 12 h or 24 h clock from your profile
- Weather, calendar, climate, locks, covers, media players, scenes
- Prayer times (Algerian calculation method), can be turned off

## Install
Needs Home Assistant 2024.11 or newer. Cameras need WebRTC support in Home Assistant.

**Home Assistant 2026.11 and newer:** Settings > Marketplace > add this repository from its link.

**Older versions, with HACS:** Custom repositories > add this repository, type **Dashboard**, then download **Maison Liquid**.

**By hand:** copy `maison-liquid.js` to `config/www/` and add `/local/maison-liquid.js` as a JavaScript module resource.

Then create a dashboard view of type *Panel* and add a manual card:

```yaml
type: custom:maison-liquid
```

## Configuration
Everything is optional. Without it, the card picks the first cameras, climate, lock, weather and calendar it finds.

```yaml
type: custom:maison-liquid
cameras:
  - entity: camera.entrance
    name: Entrance
  - entity: camera.garden
    keep_warm: true
    qualities:
      720p: camera.garden
      1080p: camera.garden_1080
climate: climate.living_room
temperature_sensor: sensor.living_room_temperature
lock: lock.front_door
weather: weather.home
calendar: calendar.home
tvs: [media_player.tv]
rooms: [living_room, kitchen, bedroom]
room_icons: { office: desk }
door: switch.gate_relay
movie_area: living_room
movie_keep_on: [light.ambient]
night_keep_on_areas: [garden]
prayer_times: false
hide_sidebar: false
```

| Option | What it does |
|---|---|
| `cameras` | Up to 4. `keep_warm` keeps the stream open, `qualities` adds a quality choice |
| `lock` | One lock or a list. **Only the locks written here can be unlocked from the card**, by holding the button. Any lock can be locked |
| `door` | One or more relays that open a gate or door (`switch`, `light`, `button`, `script`…). Opens by holding the button |
| `rooms` | Order of the rooms. The other areas follow |
| `calendar` | Also shows the form to add an event. Without it, a calendar is only read |
| `temperature_sensor` | Used when the climate device gives no room temperature |
| `movie_area`, `movie_keep_on` | Area of the movie scene, and lights it leaves on |
| `night_keep_on_areas` | Areas where the night scene leaves the lights on |
| `prayer_times` | `false` hides the prayer times |
| `hide_sidebar` | `false` keeps the Home Assistant sidebar on large screens |

3D room pictures are chosen from the area id (`living_room`, `bedroom`, `kitchen`, `bathroom`, `kids_room`, `gaming_room`, `guest_room`, `front_door`, `yard`, `garden`, `patio`). Other areas show a house. `room_icons` replaces the picture with a Material Design icon.

## Good to know
- **Wall tablet:** anyone who can touch the screen can use it. If visitors can reach the tablet, leave `lock` and `door` out, and hide gate relays and garage doors in Home Assistant or remove them from their area. Every switch and cover of an area is shown in its room, and a gate relay that is not listed in `door` works with a single tap.
- Covers with the device class `garage`, `gate` or `door` need a held button to open. All other covers open with a tap, so set the device class ("Show as") of your garage door.
- The card covers the whole screen. The menu button brings the Home Assistant sidebar back. To edit the dashboard, add `?edit=1` to its address.
- Night dimming and the screen saver are off at first. Turn them on in the palette menu.
- Only lights that belong to an area are counted and turned off by the scenes.

## Icons
The default style needs nothing. Two more styles appear in the palette menu once these integrations are installed and added (neither is included here, each has its own licence and terms):

| Style | Integration |
|---|---|
| B | [SF Symbols](https://github.com/SH1FT-W/sf-symbols) (Apple's symbols, check Apple's usage terms) |
| C | [Material Symbols](https://github.com/beecho01/material-symbols) |

## Try it
Open `demo.html` in a browser: fake home, drawn cameras, no Home Assistant needed. The demo loads its small icons from the internet (jsDelivr).

Open `tests/test.html` to run the tests: every line must start with OK.

## License
MIT. Built with the help of Claude Code.
The embedded 3D icons are [Fluent Emoji](https://github.com/microsoft/fluentui-emoji), © Microsoft Corporation, MIT, see `LICENSE-icons.txt`.
