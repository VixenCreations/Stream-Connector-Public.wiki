## Two Editions, Two Models

**Stream Connector** (the full edition) is free, local, and yours to control: no keys, no tiers, no activations. It operates under a permissive, MIT-style model - free to use, modify, redistribute, and use in personal or commercial projects.

**VixForge Haptics Nexus** (the paid edition) is a paid product with a single-user license. It requires a one-time activation with your purchase email + license key, after which it runs locally like everything else.

---

## Paid Edition (Haptics Nexus) License Rules
- Single-user license - activate once with your purchase email + license key
- Credentials stored encrypted and locally (machine-bound)
- Keeps working offline within a grace window between online re-checks
- No refunds (digital product) - full terms are provided with your purchase
- No resale, sublicensing, or sharing of license keys

A purchase that is refunded, charged back, or disputed will fail its license re-check and the paid edition will stop operating. That is license enforcement, not telemetry or a remote kill switch.

---

## Security Design
- Local execution only
- No cloud dependency
- No telemetry
- Secure WebSocket handling - more in [Security & Network Architecture](https://github.com/VixenCreations/Stream-Connector-Public/wiki/Security-&-Network-Architecture)
- VirusTotal validated
- Windows Defender validated [every build](https://github.com/VixenCreations/Stream-Connector-Public/tree/main/Windows%20Defender%20Latest)

The free Stream Connector edition never phones home. The paid Haptics Nexus edition makes exactly one kind of outbound call: it contacts the Gumroad license API to verify your key at activation and periodically afterward, sending only your license key and purchase email. No analytics, no usage tracking.

---

## Your Data
- No data collection
- No analytics
- No accounts or cloud login
- No remote kill switches on your data or your machine

You own your install. You own your data. You own the consequences.
