## Two Editions, One License Model

**Stream Connector** (the full edition) and **VixForge Haptics Nexus** (the haptics-focused edition) are built from the same engine and sold under the **same single-user license model**. Each has a feature-limited free tier plus paid Pro and Lifetime tiers - see [Pricing](https://github.com/VixenCreations/Stream-Connector-Public/wiki/Pricing).

A paid license requires a one-time activation with your purchase email + license key, after which the app runs locally like everything else. The two editions are licensed and billed separately.

> **Stream Connector is not yet available for purchase** - its store listings and activation are still being finalized, and its pricing is provisional and subject to change at release.

---

## Paid License Rules
- Single-user license - activate once with your purchase email + license key
- Credentials stored encrypted and locally (machine-bound)
- Keeps working offline within a grace window between online re-checks
- No refunds (digital product) - full terms are provided with your purchase
- No resale, sublicensing, or sharing of license keys

A purchase that is refunded, charged back, or disputed will fail its license re-check and the paid tier will stop operating. That is license enforcement, not telemetry or a remote kill switch.

---

## Security Design
- Local execution only
- No cloud dependency
- No telemetry
- Secure WebSocket handling - more in [Security & Network Architecture](https://github.com/VixenCreations/Stream-Connector-Public/wiki/Security-&-Network-Architecture)
- VirusTotal validated
- Windows Defender validated [every build](https://github.com/VixenCreations/Stream-Connector-Public/tree/main/Windows%20Defender%20Latest)

The free tier never phones home. A paid license makes exactly one kind of outbound call: it contacts the Gumroad license API to verify your key at activation and periodically afterward, sending only your license key and purchase email. No analytics, no usage tracking.

---

## Your Data
- No data collection
- No analytics
- No accounts or cloud login
- No remote kill switches on your data or your machine

You own your install. You own your data. You own the consequences.
