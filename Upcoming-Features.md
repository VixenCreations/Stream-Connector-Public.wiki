# Roadmap

This is where Stream Connector is headed: what just landed, what is being worked on, and what comes
next. Dates are targets, and details can change as the work goes on. For the full version history, see
the [Changelog](https://vixencreations.github.io/Stream-Connector-Public/docs/changelog).

> **The Python app is free and fully unlocked.** The paid Rust app is not yet available for purchase.
> Its store listings and pricing are being finalized and are provisional - see [Pricing](https://github.com/VixenCreations/Stream-Connector-Public/wiki/Pricing).

---

## Upcoming

### Rust Rewrite - *In Progress (TBD)*

Stream Connector and VixForge Haptics Nexus are being rebuilt in Rust, with a new window. Each part is
checked step by step against the current app, so it behaves the same. The
[Rust Rewrite](https://github.com/VixenCreations/Stream-Connector-Public/wiki/Rust-Rewrite) page has the details.

- Done: saved data, VRChat OSC, avatar loading, chains, live touch and live touch shapes
- Done: Intiface Central, PiShock and GiggleTech in chains and live touch, and Discord presence
- Built: DG-LAB Coyote V3 and the OwO vest
- Screens: OSC Controls, Chain Controls (with the full chain editor), PiShock Controls and Configuration are done
- Next: Support

### Easter eggs - *Planned (TBD)*

Trying to break the app on purpose? It might have something to say about that. Easter eggs are coming
to both the current app and the new Rust app.

- They change what the app says, never what it does. Anything that would break something is still caught, same as now
- An easter egg never sets off a device, and the stop buttons always stop right away

### Joystick TV - *In Progress (TBD)*

Joystick TV is coming to Stream Connector in the new Rust app. Tips, follows, subscriptions and chat
commands from your Joystick TV stream can run your chains.

- Built: signing in with your Joystick TV account, staying connected, and the four chain triggers
- Tips can be limited to an amount range or a tip menu item. Chat commands work like !buzz
- Next: testing with streamers on live Joystick TV streams

### VixForge Haptics Nexus Release - *Planned (TBD)*

VixForge Haptics Nexus is the haptics-only edition, for VRChat and your devices. It leaves out the
streaming side, so it stays small and focused.

- Works with Intiface Central, PiShock, the OwO vest, GiggleTech and DG-LAB Coyote V3
- Live touch from SPS / OGB, and a Custom OSC trigger that drives your devices from any avatar parameter
- Tune each motor on a toy separately, with its own Interval and Step
- Manage Filters lets you see and change which noisy avatar parameters the app ignores, with no restart
- Your settings, devices, controls, chains and logs live in one local file, `saved/app.db`, so backing up or starting fresh is easy

### Stream Connector Release - *Planned (TBD)*

VixForge Stream Connector is the full edition: everything in Haptics Nexus, plus your stream. Events
from your stream can run chains and drive your devices.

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
