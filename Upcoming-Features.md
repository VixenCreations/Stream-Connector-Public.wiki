# Roadmap

This is where Stream Connector is headed: what just landed, what is being worked on, and what comes
next. Dates are targets, and details can change as the work goes on. For the full version history, see
the [Changelog](https://vixencreations.github.io/Stream-Connector-Public/docs/changelog).

> **The Python app is free and fully unlocked.** The paid Rust app is not yet available for purchase.
> Its store listings and pricing are being finalized and are provisional - see [Pricing](https://github.com/VixenCreations/Stream-Connector-Public/wiki/Pricing).

---

## Upcoming

### Rust Rewrite - *In Progress (TBD)*

Stream Connector and VixForge Haptics Nexus are being rebuilt in Rust, with a new window. Each part is checked step by step against the current app, so it behaves the same. The [Rust Rewrite](https://github.com/VixenCreations/Stream-Connector-Public/wiki/Rust-Rewrite) page has the details.

- Done: saved data, VRChat OSC, avatar loading, chains, live touch and live touch shapes
- Done: Intiface Central, PiShock and GiggleTech in chains and live touch, and Discord presence
- Built: DG-LAB Coyote V3, the OwO vest, Lovense, chatbox messages, starter chains and the setup assistant
- Built: PiShock over USB, and serial devices: your own builds, TCode strokers, OpenShock hubs and the Lovense USB dongle
- Screens: every screen is in. The Rust App Guide has a picture of each one
- Built: light and dark themes that can follow Windows, your own colors, and a fresh look
- Built: steps that wait a set time, starter chains made for your avatar, and an Automations screen
- Built: 18 overlays for OBS, OpenShock, printing, and the License screen
- Next: TikFinity, Streamer.bot and the local API

### Easter eggs - *Planned (TBD)*

Trying to break the app on purpose? It might have something to say about that. Easter eggs are coming to both the current app and the new Rust app.

- They change what the app says, never what it does. Anything that would break something is still caught, same as now
- An easter egg never sets off a device, and the stop buttons always stop right away

### Joystick TV - *In Progress (TBD)*

Joystick TV is coming to Stream Connector in the new Rust app. Tips, follows, subscriptions and chat commands from your Joystick TV stream can run your chains.

- Built: signing in with your Joystick TV account, staying connected, and the four chain triggers
- Tips can be limited to an amount range or a tip menu item. Chat commands work like !buzz
- Built: goals, tip for time, timers, and waits and limits for chat commands
- Built: chat, tips and goals on your stream with the overlays
- Next: testing with streamers on live Joystick TV streams

### Chatbox messages - *In Progress (TBD)*

Your VRChat chatbox can show a list of messages that take turns, and chains can post their own. Coming to the new Rust app.

- Built: write a few lines, pick how long each one stays up, and they cycle in order or at random
- Built: the time and your avatar in a message, and a chain step that posts one, like "Thanks for the follow!"
- Built: your devices and their battery, the song playing on your PC, stream uptime, and CPU and RAM use
- Built: what viewers can do right now, and the name and tip that set a chain off
- Next: testing in VRChat

### Starter chains for streamers - *In Progress (TBD)*

Ready-made chains you can add in one click and then make your own, instead of building every chain from scratch.

- Built: Joystick TV tips at four sizes, follows, subscriptions, a !buzz chat command, and live touch
- They use the devices you have connected. PiShock starter chains only vibrate, and DG-LAB starts unticked
- Built: sets for your avatar: finishers near the end of a buzz, build-ups, !edge with drip, touch reactions, PCS lust, RimoShop positions and stream routines
- Next: sets for TikTok gifts once TikFinity is in the new app

### Setup assistant - *In Progress (TBD)*

A first-run guide that finds what you have and gets your first chain working in a few clicks.

- Built: it opens the first time you start the new app, and again from Support
- Finds VRChat, Intiface Central and the devices you have already set up
- Reads the avatar you are wearing and spots its SPS / OGB touch zones
- Offers the starter chains, then ends with a short, gentle test so you know it all works

### Lovense over Bluetooth - *In Progress (TBD)*

Connect Lovense toys straight from the app over your PC's Bluetooth, with nothing else to install. Intiface Central keeps working just like it does now.

- Built: connecting toys over your PC's Bluetooth, and using them in chains and live touch
- Built: the Lovense USB dongle, both models, for PCs without Bluetooth. Tested with a real Hush
- Vibration, rotation, thrusting, depth and air control, for the toys that have them
- We are also looking at toys with sensors, like Mission 2, sending what they feel back to your avatar

### Stream overlays - *In Progress (TBD)*

Overlays for OBS that react to your stream, your chains and your toys. They live on the Stream Toys screen in the new Rust app, and run on your own PC.

- Built: a tip jar, a spin wheel with your own prizes, tug of war, a hype meter, token rain and top tippers
- Built: a chat box, alerts, recent events, goals, and interaction text that shows what viewers can do right now
- Built: toy status, touch pulse, toy reactions, now playing, and starting soon, be right back and end screens
- Built: your own MP3 for any sound, each with its own volume
- Next: testing in OBS on live streams

### OpenShock - *In Progress (TBD)*

OpenShock shockers work in the new Rust app next to PiShock ones, in chains, live touch and the emergency stop.

- Built: connect with a token from your OpenShock account, with no PiShock account needed
- Built: your own shockers and ones shared with you, and your own OpenShock server if you run one
- Built: an OpenShock hub on a USB cable, as a serial device
- Next: testing with real shockers

### USB devices - *In Progress (TBD)*

Plug devices into your PC with a USB cable and drive them straight from the new app, with no Intiface Central and no cloud service in between.

- Built: your PiShock hub over USB. Its shockers keep working when PiShock's servers are down, and the emergency stop reaches them
- Built: your own Arduino or ESP32 build, with the line it should get for each power level
- Built: TCode strokers like OSR2 and SR6, OpenShock hubs, and the Lovense USB dongle
- Next: testing TCode and OpenShock with real devices

### Automations - *In Progress (TBD)*

Everyday helpers in the new Rust app that run on their own, so you can stay in the moment.

- Built: an AFK helper that stops your toys and posts an AFK line, then picks up again when you are back
- Built: face automation for avatars with face tracking but no tracker: blinks, eye movement and a mouth that follows your voice
- Built: chatbox reminders, outfit presets you can turn into chains, and a panic hotkey that stops everything
- Next: testing in VRChat

### Printers - *In Progress (TBD)*

Yes, really: a chain can print. Hook up a label or receipt printer and print a viewer's name when they tip or subscribe.

- Built: any printer Windows can already print to, over USB or Bluetooth, normal or receipt
- Built: you write the note, with places for the viewer's name, the tip and their message
- Built: a print limit for each stream, so a tip storm can't empty the roll
- Next: testing with real printers
- Small Bluetooth thermal printers that Windows has no driver for may follow later

### VixForge Haptics Nexus Release - *Planned (TBD)*

VixForge Haptics Nexus is the haptics-only edition, for VRChat and your devices. It leaves out the streaming side, so it stays small and focused.

- Works with Intiface Central, Lovense, PiShock, OpenShock, the OwO vest, GiggleTech and DG-LAB Coyote V3
- Live touch from SPS / OGB, and a Custom OSC trigger that drives your devices from any avatar parameter
- Tune each motor on a toy separately, with its own Interval and Step
- Manage Filters lets you see and change which noisy avatar parameters the app ignores, with no restart
- Your settings, devices, controls, chains and logs live in one local file, `saved/app.db`, so backing up or starting fresh is easy

### VixForge Stream Connector Release - *Planned (TBD)*

VixForge Stream Connector is the full edition: everything in Haptics Nexus, plus your stream. Events from your stream can run chains and drive your devices.

- TikTok gifts, subscriptions and diamond counts, through TikFinity
- Streamer.bot can run any chain, so its Twitch, YouTube, Kick and timer triggers can too

### Exploring

- **Audio Sync trigger** - read a live audio signal and drive outputs from it, syncing haptics, OSC, and chains to music or voice in real time (continuous and threshold modes, fanning out to every enabled integration).
- **bHaptics gear** - TactSuit and Tactosy wearables as another haptic output, driven by the same triggers and chains as the OwO vest.
- **Razer Wyvern haptics** - Razer Wyvern hardware as an output for chains and live touch.

---

## Ongoing Focus

- **Stability** - keeping the app steady through long, busy sessions, with chains that fire once and stop buttons that stop right away.
- **Broader device support** - more devices, and more of what each device can do, working right out of the box.
- **Deeper VRChat integration** - more from OSCQuery and SPS / OGB: richer live touch, smoother avatar changes, and values that stay in step with your avatar.
- **Better security** - watching for security fixes in the libraries the app uses, and updating them as fixes come out.

---

## Recently Shipped

- **v7.5.0** - GiggleTech and DG-LAB Coyote V3 support, saved data moved to a single plain `saved/app.db` (no longer encrypted), signed releases, a much easier 90-day offline licence window, and Python 3.13.
- **v7.4.0** - Seven live touch shapes, PiShock shock-on-touch behind a fixed safety envelope with in-editor placement guidance, and a fix for SPS / OGB zones coming up empty.
- **v7.3.0** - An instant hard stop for every device, a quieter activity log, and a launch update check.
- **v7.2.0** - Manage Filters UI, a unified OSC filters database (filters.db), and clean backup foldering.
- **v7.1.0** - Optional, edition-aware Discord Rich Presence through your local Discord app only.
- **v7.0.0** - Custom OSC trigger (drive from any OSC parameter), per-device motor-selection modes, and a true hard stop for the running chain.
- **v6.12.0** - Persistent session logs in a size-capped local database and a quieter antivirus/sandbox footprint.
- **v6.11.0** - One-time license activation with a 14-day offline grace window and an encrypted, machine-bound settings store (secure.db).
- **v6.10.0** - Per-actuator Interval/Step tuning, full multi-motor drive, and custom SPS/OGB contact names.
- **v6.9.0** - Live VRChat touch (SPS / OGB) as a first-class input and the full Buttplug command surface on protocol v4.

For the complete list, see the [Changelog](https://vixencreations.github.io/Stream-Connector-Public/docs/changelog).
