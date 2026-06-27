# 📁 Stream Connector - File Structure Overview

This document outlines the directory layout used by **Stream Connector**, including where configuration, user data, and runtime assets are stored.

---

## 📦 Root Directory

```
Stream Connector/
│
├── Stream Connector.exe
├── saved/
└──── giftMapping.json
```

---

## 🗂️ `saved/` - Persistent Application Data

All user-generated and runtime data lives here.  
This directory is safe to back up and migrate between installs.

```
saved/
├── changelogs/
├── config/
├── controls/
└── userdata/
```

---

## 📝 `saved/changelogs/` - Release Tracking

Used by the UI to display update history.

```
saved/changelogs/
└── version.json     # Parsed at runtime for release notes display
```

---

## ⚙️ `saved/config/` - Application Configuration

Core configuration and runtime behavior settings.

```
saved/config/
├── devices/
│   └── *.json       # Registered PiShock devices
│
├── filters/
│   ├── noisy_parameters.json   # User-defined log filtering
│   └── nuclear.json            # Aggressive debug filtering
│
├── routing/                     # (v6.3+)
│   └── osc_config.json          # OSC / VRChat network config
│                                # Uses OSCQuery when available
```

---

## 🔐 `saved/userdata/` - License & Identity

Contains license and entitlement data.

```
saved/userdata/
└── license.json          # Encrypted with 4 way handshake
```

**Notes:**
- Generated automatically on first launch
- Stores both:
  - DRM validation data
  - Supporter / tier entitlement info
- Required for app startup

---

## 🎛️ `saved/controls/` - Control & Logic System

This is the heart of Stream Connector’s automation engine.

```
saved/controls/
├── chains/
│   ├── *.json            # Active chain definitions
│   └── backup/           # Auto-generated backups
│
├── export/
│   └── *.json            # Portable chains for sharing/importing
│
├── owo/
│   └── *.owo             # OwO Sensations Creator files
│
└── backup/
    └── *.json            # Global control backups
```

---

## 🧩 Root Files

```
giftMapping.json
```

- Required for:
  - Chain preview rendering
  - Gift → action resolution
  - UI icon and value mapping
- Must exist for the editor to function correctly

---

## 📌 Additional Notes

- All persistent data lives under `saved/`
- Deleting `saved/` resets the application (except the executable)
- `license.json` is regenerated if missing
- Structure is forward-compatible with upcoming modular expansions
