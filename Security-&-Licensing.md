## Two Editions, One License Model

**Stream Connector** (the full edition) and **VixForge Haptics Nexus** (the haptics-focused edition) are built from the same engine and sold under the **same single-user license model**. Each has a feature-limited free tier plus paid Pro and Lifetime tiers - see [Pricing](https://github.com/VixenCreations/Stream-Connector-Public/wiki/Pricing).

A paid license requires a one-time activation with your purchase email + license key, after which the app runs locally like everything else. The two editions are licensed and billed separately.

> **Stream Connector is not yet available for purchase** - its store listings and activation are still being finalized, and its pricing is provisional and subject to change at release.

---

## Paid License Rules
- Single-user license - activate once with your purchase email + license key
- Your key and email are stored locally, in the app's own database, and no hardware identifier is collected
- Keeps working offline for up to 90 days between successful online re-checks, and a server outage never locks you out
- No refunds (digital product) - full terms are provided with your purchase
- No resale, sublicensing, or sharing of license keys

A purchase that is refunded, charged back, or disputed will fail its license re-check and the paid tier will stop operating. That is license enforcement, not telemetry or a remote kill switch.

---

## Security Design
- Local execution only
- No cloud dependency
- No telemetry
- Secure WebSocket handling - more in [Security & Network Architecture](https://github.com/VixenCreations/Stream-Connector-Public/wiki/Security-&-Network-Architecture)
- Every release is scanned on VirusTotal before it ships, and the results are published

**About antivirus warnings, honestly.** Stream Connector is a packaged Python app with a
self-signed certificate and few downloads, so a handful of engines out of about seventy will give it
a generic machine-learning verdict. That includes Windows Defender at times. These are false
positives, and the [Security](https://github.com/VixenCreations/Stream-Connector-Public/wiki/Security)
page explains each behaviour that causes one and why it is there. We are not going to tell you the
app is "Defender validated" when it is not.

The free tier never phones home. A paid license makes exactly one kind of outbound call: it contacts the Gumroad license API to verify your key at activation and periodically afterward, sending only your license key and purchase email. No analytics, no usage tracking.

---

## Your Data
- No data collection
- No analytics
- No accounts or cloud login
- No remote kill switches on your data or your machine

You own your install. You own your data. You own the consequences.
