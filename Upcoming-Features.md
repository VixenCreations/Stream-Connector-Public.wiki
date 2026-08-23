# Roadmap

Stream Connector is in active re-development. This is the working roadmap: what has recently landed,
what the engine is being built toward, and the items that are next. Because the project is being
rebuilt, dates are targets and specifics can change as work progresses. For the full version history,
see the [Changelog](https://vixencreations.github.io/Stream-Connector-Public/docs/changelog).

> **Stream Connector is not yet available for purchase.** Its store listings and pricing are being
> finalized and are provisional - see [Pricing](https://github.com/VixenCreations/Stream-Connector-Public/wiki/Pricing).

---

## Upcoming

### VixForge Haptics Nexus Release - *Planned (TBD)*

VixForge Haptics Nexus debuts as a dedicated, haptics-only sister application built on the unified
v6/v7 execution engine. It omits streaming event sources for a lean footprint while introducing
per-actuator hardware routing and high-frequency custom OSC triggers.

- Compiles as a standalone edition, fully excluding TikTok, TikFinity, and Streamer.bot modules for a pure VRChat and hardware focus.
- Consolidates settings, saved devices, license state, controls, chains, and logs into a single local SQLite database (saved/app.db) that is easy to back up and easy to reset.
- Deploys a Custom OSC trigger system that evaluates arbitrary OSC addresses at high frequency to drive live, proportional fan-out across Intiface, PiShock, and OwO continuous drives.
- Overhauls Intiface routing to support per-actuator interval limits and stepping, enabling concurrent, distinct waveform modes on complex multi-actuator hardware.
- Consolidates OSC noise and filter data into a WAL-enabled SQLite FilterStore with cache-first loading, eliminating per-message filesystem reads on the OSC hot path.
- Transitions logging to a bounded SQLite sink that retains session history across runs.
- Integrates an edition-aware Discord Rich Presence on a dedicated worker so the main OSC and hardware loops stay undisrupted.

### Stream Connector Release - *Planned (TBD)*

The core live-streaming event ingestion engine, built on the unified v6/v7 execution engine. This
milestone focuses on high-throughput event processing, database-backed configuration, and workspace
lifecycle management.

- Maintains full orchestration of the live-streaming pipeline: native, concurrent hooks for TikTok, TikFinity, and Streamer.bot.
- Centralizes parameter and OSC filters into a single SQLite database, replacing legacy JSON files to reduce disk I/O on the streaming hot path.
- Adds a UI for real-time visualization, editing, and live hot-reloading of active parameter filters.
- Shares the unified single-database store (saved/app.db), keeping settings, saved devices, controls, chains, and logs in one local file with no cloud component.
- Isolates incoming WebSocket and webhook loops into dedicated worker threads to protect the core pipeline during audience event floods.
- Routes backup files into dedicated directories to prevent workspace decay during high-volume sessions.

### Exploring

- **Audio Sync trigger** - read a live audio signal and drive outputs from it, syncing haptics, OSC, and chains to music or voice in real time (continuous and threshold modes, fanning out to every enabled integration).
- **bHaptics gear** - TactSuit and Tactosy wearables as another haptic output, driven by the same triggers and chains as the OwO vest.
- **Razer Wyvern haptics** - Razer Wyvern hardware as an output for chains and live touch.

---

## Ongoing Focus

- **Stability** - keeping the execution engine dependable under sustained, heavy use: deterministic dispatch, no double-firing, reliable stop controls.
- **Broader device support** - widening the command surface and known-device coverage so more hardware works out of the box.
- **Deeper VRChat integration** - more from OSCQuery and SPS / OGB: richer live-touch, cleaner avatar-change handling, and drift-free state.
- **Better cyber security** - ongoing monitoring and remediation of new CVE flaws in dependencies.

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
