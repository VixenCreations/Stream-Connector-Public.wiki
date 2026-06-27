# 🔐 Security & Network Architecture

Stream Connector is designed to operate **entirely locally** with **no external inbound access**.  
All networking is explicit, scoped, and bound to `127.0.0.1` unless otherwise stated.  

This page documents **every exposed port**, **what it does**, **what data path it uses**, and **why it exists**.  

### **Later Revision 6.3.0.0 Changes this to include `Stream Connector\saved\config\routing` where all network json will live for user configuration.**
---

## 🧭 Network Overview

| Component | Protocol | Address | Port | Purpose | External Access |
|----------|----------|--------|------|---------|-----------------|
| OSC Input | UDP | 127.0.0.1 | 9001 | Receives OSC messages from VRChat | ❌ Local only |
| OSC Output | UDP | 127.0.0.1 | 9000 | Sends OSC commands to VRChat | ❌ Local only |
| OSC Advertise | UDP | 127.0.0.1 | 9011 | VRChat OSC discovery | ❌ Local only |
| OSCQuery | HTTP | 127.0.0.1 | 8085 | Avatar parameter discovery | ❌ Local only |
| Streamer.bot WS | WebSocket | 127.0.0.1 | 8080 | Streamer.bot integration | ❌ Local only |
| Internal API | HTTP | 127.0.0.1 | 8832 | Local control API | ❌ Local only |
| External API | HTTP | 127.0.0.1 | 8840 | Controlled external triggers | ❌ Local only |
| Intiface Central | WebSocket | 127.0.0.1 | 12345 | Local haptic device control | ❌ Local only |
| PiShock Broker | WSS | broker.pishock.com | 443 | Real-time device control channel | ✅ Outbound only |
| PiShock REST APIs | HTTPS | auth.pishock.com / ps.pishock.com | 443 | Auth + device discovery + share retrieval | ✅ Outbound only |

---

## 🔒 Port & Service Breakdown

### 🎮 OSC (VRChat Integration)

| Setting | Value | Description |
|------|------|------|
| OSC Input | `127.0.0.1:9001` | Receives avatar parameter changes |
| OSC Output | `127.0.0.1:9000` | Sends OSC commands to VRChat |
| OSC Advertise | `127.0.0.1:9011` | Used for OSC discovery |
| OSCQuery | `127.0.0.1:8085` | Exposes avatar parameter metadata |

✔ Localhost only  
✔ No external exposure  
✔ Standard VRChat OSC ports  

---

### 🤖 Streamer.bot Integration

| Setting | Value |
|------|------|
| Protocol | WebSocket |
| Address | `ws://127.0.0.1:8080/` |
| Direction | Local-only |
| Purpose | Event triggers, automation, control |

**Security Notes**
- No remote access
- Strict message validation
- Automatic reconnect with backoff
- No unauthenticated inbound connections

---

### 🌐 Internal API (Stream Connector Core)

| Setting | Value |
|------|------|
| Host | 127.0.0.1 |
| Port | 8832 |
| Protocol | HTTP |
| Scope | Internal logic execution |

Used for:
- Action execution
- Module coordination
- UI-triggered operations

✔ Local-only  
✔ No external exposure  
✔ Protected by application logic  

---

### 🔌 External API (Controlled Access)

| Setting | Value |
|------|------|
| Host | 127.0.0.1 |
| Port | 8840 |
| Protocol | HTTP |
| Purpose | External automation & integrations |

Used for:
- Companion tools
- Automation bridges
- Developer integrations

**Security Controls**
- Localhost-only binding
- No remote access
- Strict payload validation
- No arbitrary code execution

---

### 🧠 Intiface Integration

| Component | Value |
|------|------|
| Service | Intiface Central |
| Protocol | WebSocket |
| Address | `127.0.0.1:12345` |
| Scope | Local device control |
| External Access | ❌ None |

**Security Notes**
- Local-only connection
- Requires user-approved device pairing (within Intiface)
- No cloud relay
- No background listeners opened by Stream Connector

---

## ⚡ PiShock Integration

PiShock uses **two network paths**:
1) **Outbound HTTPS** for authentication + device discovery  
2) **Outbound WSS** for real-time control (broker)

---

### 1) PiShock Broker (Real-Time Control)

| Component | Details |
|------|------|
| Protocol | Secure WebSocket (WSS) |
| Endpoint | `wss://broker.pishock.com/v2` |
| Direction | Outbound only |
| Auth | API key + username |
| Safety | Busy-gated, rate-limited |

**Protections Implemented**
- Thread-safe dispatch
- Busy-lock enforcement
- No overlapping commands
- Automatic reconnect with exponential backoff
- UI escalation + cooldown suppression
- Emergency stop support
- Device-level safety validation

---

### 2) PiShock REST Endpoints (Auth + Device Discovery)

These endpoints are used to validate credentials, fetch owned devices, and fetch shared devices.

| Endpoint | Protocol | Purpose | Data Scope | Direction |
|---------|----------|---------|------------|----------|
| `https://auth.pishock.com/Auth/GetUserIfAPIKeyValid` | HTTPS | Validates API key + username; returns UserId when valid | Auth validation + UserId | Outbound only |
| `https://ps.pishock.com/PiShock/GetUserDevices` | HTTPS | Retrieves owned hubs + shockers for the account | Owned devices list | Outbound only |
| `https://ps.pishock.com/PiShock/GetShareCodesByOwner` | HTTPS | Retrieves share codes owned by the user | Share codes list | Outbound only |
| `https://ps.pishock.com/PiShock/GetShockersByShareIds` | HTTPS | Retrieves shared shockers by share IDs | Shared device list | Outbound only |

**Security Notes**
- Outbound HTTPS only (port 443)
- No inbound ports opened on your machine
- Used for discovery/configuration, not inbound control
- Requests are initiated only by Stream Connector while connecting/refreshing devices

---

## 🌐 External Links (User-Initiated Only)

These links are **not APIs** and **do not transmit data** automatically.  
They are opened **only when the user clicks a button/link**.

| Resource | Purpose | URL |
|--------|---------|-----|
| Vixen Links | Creator hub | https://VixenCreations.carrd.co/ |
| TikFinity | TikTok integration platform | https://tikfinity.zerody.one/ |
| PiShock | Device platform | https://www.pishock.com/#/ |
| Ko-fi | Creator support | https://ko-fi.com/VixenCreations |
| Support Discord | Support / community | https://discord.gg/AzjwzMJU6K |

---

## 💖 Support / Help Buttons (Browser-Only)

| Button | Behavior | Method | Data Sent |
|--------|----------|--------|----------|
| Support Me | Opens Ko-fi | System browser | None |
| Contact Support | Opens Discord invite | System browser | None |

**Security Notes**
- No background requests
- No telemetry
- Opens the system default browser only
- No application secrets are transmitted by clicking these links

---

## 🛡️ Security Guarantees

✔ No inbound internet-facing ports  
✔ No cloud execution  
✔ No remote command access  
✔ No telemetry / analytics by default  
✔ Local-only APIs  
✔ Explicit user consent for device integrations  
✔ Rate-limited command execution  
✔ Crash-safe reconnect logic  
✔ Emergency stop support  

---

## 🚨 Safety Features

- Global execution locks / busy gates
- Device-level cooldown handling
- Emergency Stop (E-STOP)
- Automatic disconnect + recovery
- UI-based error escalation
- Popup cooldown suppression (anti-spam)
- No hidden services
- No background internet listeners

---

## 🔍 Transparency Commitment

Stream Connector:

- ❌ Does not open firewall ports for inbound access  
- ❌ Does not expose your machine to the internet  
- ❌ Does not allow remote control endpoints  
- ❌ Does not transmit personal user data as telemetry  

All communication is:
- Local (127.0.0.1) where possible  
- Explicit and initiated by the app  
- User-controlled and auditable  

---

## ✅ Summary

Stream Connector’s security model is:

✔ Local-first  
✔ Secure-by-default  
✔ Explicitly scoped  
✔ Transparent  
✔ Safe for live streaming environments  

You control what runs.  
You control what connects.  
Nothing happens without your consent.

---
