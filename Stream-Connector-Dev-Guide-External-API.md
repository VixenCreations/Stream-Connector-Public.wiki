# 🌐  Overview

The **External Integration API** provides a safe, local-only HTTP interface that allows third-party tools, automation systems, and companion applications to trigger actions inside Stream Connector.

This API is designed to be:
- 🔒 Secure
- 🧠 Deterministic
- ⚡ Fast
- 🧩 Easy to integrate
- 🛑 Safe for live environments

It runs on a **dedicated local Flask server** and is **never exposed to the internet**.

---

## 🔌 Server Details

| Property | Value |
|--------|------|
| Protocol | HTTP |
| Host | `127.0.0.1` |
| Port | `8840` |
| Binding | Localhost only |
| Auth | None (local access only) |
| Threading | Enabled |
| CORS | Explicitly allowed |

---

## 📡 Available Endpoints

### `GET /api/external/info`

Returns basic metadata about the External API.

#### Response
```json
{
  "data": {
    "name": "Stream Connector External API",
    "author": "@VixenCreations",
    "version": "x.y.z"
  }
}
```

---

### `GET /api/external/list`

Returns all registered external hooks available for execution.

#### Response
```json
{
  "data": [
    {
      "provider": "example",
      "commandId": "trigger_thing",
      "description": "Example external hook"
    }
  ]
}
```

---

### `POST /api/external/exec`

Executes an external hook.

This endpoint supports:
- JSON body
- Form data
- Query parameters

All inputs are normalized automatically.

---

## 🧩 Request Format

### JSON Body (Recommended)

```json
{
  "provider": "example_provider",
  "commandId": "example_command",
  "context": {
    "user": "viewer123",
    "message": "hello world"
  }
}
```

### Form Data (Fallback)
```
provider=example_provider
commandId=example_command
context={"foo":"bar"}
```

### Query Params (Fallback)
```
/api/external/exec?provider=example&commandId=test
```

---

## 🧠 Context Handling

The `context` field:
- May be an object or JSON string
- Is passed directly to the execution layer
- Is not executed or evaluated
- Is safe for structured data

Example:
```json
{
  "context": {
    "user": "chat_user",
    "bits": 100,
    "source": "twitch"
  }
}
```

---

## ⚙️ Execution Flow

```text
External Tool
     ↓
HTTP Request (localhost)
     ↓
Input Normalization
     ↓
Validation
     ↓
execute_external_hook()
     ↓
Stream Connector Engine
```

---

## 🔐 Security Model

✔ Localhost-only binding  
✔ No public exposure  
✔ No authentication required (local only)  
✔ No command execution  
✔ No eval / dynamic code  
✔ Safe JSON handling  
✔ Graceful error handling  

---

## 🚨 Error Handling

Errors always return HTTP 200 to avoid breaking bot integrations.

### Example Error Response
```json
{
  "ok": false,
  "error": "provider and commandId required"
}
```

This ensures compatibility with:
- Streamer.bot
- OBS Webhooks
- Automation tools
- Custom scripts

---

## 🧪 Example Usage

### Python Example

```python
import requests

payload = {
    "provider": "demo",
    "commandId": "fire_effect",
    "context": {
        "user": "viewer123"
    }
}

requests.post("http://127.0.0.1:8840/api/external/exec", json=payload)
```

---

## 🛡️ Safety Guarantees

- No remote access
- No inbound ports exposed
- No arbitrary code execution
- No background listeners
- No telemetry
- Fully auditable behavior

---

## ✅ Summary

The External Integration API is:

✔ Safe  
✔ Local-only  
✔ Deterministic  
✔ Tool-friendly  
✔ Automation-ready  
✔ Designed for creators  

It allows controlled interaction with Stream Connector while maintaining strict security boundaries.

---
