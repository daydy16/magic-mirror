# magic-mirror

A touch-enabled magic mirror in my hallway that runs my whole smart home. It shows a live 3D model of the apartment, cameras, calendar and weather, and you can talk to it.

> **Update December 2026:** The mirror no longer runs MagicMirror². It shows a native Home Assistant dashboard in kiosk mode and works as a voice assistant. The original 2023 setup is described further down under [Version 1](#version-1-2023-magicmirror).

## Showcase

The showcase video shows version 1 (MagicMirror² in an iframe):

[![Showcase Video](https://img.youtube.com/vi/HoU3uVTFj8k/0.jpg)](https://www.youtube.com/watch?v=HoU3uVTFj8k)

## Hardware

Finding a screen and a spy mirror that still let touch through was the hardest part.

- **Raspberry Pi 5** (upgraded from the Pi 4; you need the extra power for the 3D floorplan)
- [Iiyama touch monitor](https://iiyama.com/de_de/produkte/prolite-tf2234mc-b7x/), mounted in portrait (1080×1920). It has to support "touch through glass".
- [Spy mirror](https://www.glas-star.de/pages/smart-mirror-glas). As far as I know, only Pilkington's MirroView™ lets touch through. I use the 4 mm version.
- [Wall mount](https://amzn.eu/d/0x3sJC1) plus 3D-printed parts that hold the mirror in front of the monitor, so no frame is needed
- A small USB microphone for voice. The sound comes out of the monitor's speakers over HDMI.
- A WLED LED strip as ambient light, and a smart plug that measures power (about 26 W with the screen on, about 8 W with it off)

## Software

### Kiosk

- Raspberry Pi OS (Bookworm, Wayland/labwc) and Chromium in kiosk mode, started by one script
- Home Assistant switches the screen on and off through shell commands that call `wlopm` (DPMS). The browser keeps running, so the screen is back instantly. It turns off at night and when nobody is home.
- [Browser Mod](https://github.com/thomasloven/hass-browser_mod) lets Home Assistant navigate the mirror and open popups on it.

### Dashboard

The mirror shows a native Home Assistant dashboard. It has a dark theme without card backgrounds, so it looks like text floating behind the glass, with gold accents.

- **Live 3D floorplan:** a custom Lovelace card built on three.js. The model comes from Sweet Home 3D. It shows lights, doors, windows, blinds, heating, weather and even the robot vacuum's path in real time. On the Pi it bakes the lighting once and then blends 2D layers, so fades stay smooth without real-time rendering.
- **Clock and weather:** [clock-weather-card](https://github.com/pkissling/clock-weather-card)
- **Calendar:** [calendar-card-pro](https://github.com/alexpfau/calendar-card-pro)
- **Status lines:** open windows and doors, room temperatures, and an alert band that only appears when something needs attention (front door open too long, washing machine done, bins to take out, car battery low)
- **Cameras:** [advanced-camera-card](https://github.com/dermotduffy/advanced-camera-card), streamed from Frigate's go2rtc. A baby monitor view switches on automatically in the evening.
- **Media:** [mini-media-player](https://github.com/kalkih/mini-media-player), shown only while music is playing
- **Room popups:** tap a room on the floorplan to open a popup with its lights, blinds and thermostat ([Bubble Card](https://github.com/Clooos/Bubble-Card), [decluttering-card](https://github.com/custom-cards/decluttering-card), [card-mod](https://github.com/thomasloven/lovelace-card-mod), [layout-card](https://github.com/thomasloven/lovelace-layout-card))

### Voice assistant

The mirror is a full Home Assistant voice satellite that runs in the browser, through [Voice Satellite](https://github.com/jxlarrea/voice-satellite-card-integration).

- Wake word "Okay Nabu" with microWakeWord, running locally in the browser
- Speech-to-text and text-to-speech stay inside the house, on a Mac mini
- Answers can bring up real, interactive dashboard cards on the mirror, not just spoken text

### Automations

- **Doorbell:** the screen wakes up, the doorbell camera opens with a button to unlock the door, and after 45 seconds everything goes back.
- **Night and away:** the screen goes dark with the "good night" routine or when nobody is home, and comes back with the morning routine.
- **Inactivity:** after a while the mirror returns to its main view.

### Lessons learned

- The Pi 5 has no hardware H.264 decoder, so every camera stream costs real CPU. Use small sub-streams through go2rtc (MSE or WebRTC) and never fall back to MJPEG. One forgotten MJPEG stream kept the Pi at load 6 for hours.
- Chromium only goes fullscreen if the screen is on when it starts. Restart the kiosk with the screen on.
- On a plain-HTTP local Home Assistant, the microphone needs a Chromium policy (`OverrideSecurityRestrictionsOnInsecureOrigin`). Also start Chromium with `--disable-features=WebRtcPipeWireCamera`, or `enumerateDevices()` hangs forever on a kiosk without a portal.
- Endless CSS animations are expensive on a Pi. Measure them with `document.getAnimations()` before you blame the hardware.

## Version 1 (2023): MagicMirror²

The first version ran the [MagicMirror² platform](https://magicmirror.builders/) inside an iframe on a Home Assistant dashboard, with modules such as [Home Assistant Display](https://github.com/wonderslug/MMM-HomeAssistantDisplay), [SmartTouch](https://github.com/EbenKouao/MMM-SmartTouch) and [MMM-Remote-Control](https://github.com/Jopyth/MMM-Remote-Control). Browser Mod switched the view when the doorbell rang, the vacuum was running or music was playing. [WebRTC Camera](https://github.com/AlexxIT/WebRTC), [Xiaomi Cloud Map Extractor](https://github.com/PiotrMachowski/Home-Assistant-custom-components-Xiaomi-Cloud-Map-Extractor) and [OwnTone](https://github.com/owntone/owntone-server) provided the content.

In 2026 I replaced it with the native dashboard. The iframe added a second app to maintain, and Home Assistant's own cards had become good enough to do everything directly.
