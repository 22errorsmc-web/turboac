<p align="center">
  <img src="assets/logo.png" alt="TurboAC" width="420">
</p>

<h1 align="center">TurboAC</h1>

<p align="center">
  <strong>Evidence-first anticheat for Paper servers.</strong><br>
  Proof before punishment. Lag is not cheating.
</p>

<p align="center">
  <a href="https://turboac-storefront.pages.dev/">Storefront</a> ·
  <a href="https://discord.gg/dG2bYSUJG2">Discord</a> ·
  <a href="https://github.com/22errorsmc-web/turboac/releases/latest">Download</a> ·
  <a href="docs/installation.md">Install guide</a>
</p>

---

## What it is

TurboAC is combat protection for modern Paper servers. It watches combat carefully, collects clear reviewable evidence, supports staff review, and leaves punishment strictness under the server owner's control.

It is evidence-first rather than suspicion-first: detection decisions are measured against vanilla mechanics, real latency, and the player's own recent behavior. One lag spike is not evidence. One weird tick is not a cheater. TurboAC demands repetition before judgment, scaled by each player's connection quality.

## The checks

Six combat checks, done properly — no movement-check spam, no chat-filter theatre:

| Check | What it catches |
|---|---|
| **Reach** | Attacks landing beyond what vanilla reach allows for the weapon in hand |
| **Hitboxes** | Hits connecting while the attacker's crosshair is measurably off the target |
| **Trigger Bot** | Inhumanly consistent swing timing against the attack cooldown |
| **Aim Assist** | Aim rotation patterns that repeat beyond human consistency |
| **Velocity** | Knockback reduction or elimination |
| **Jump Reset** | Inhumanly consistent jump-key reactions to knockback |

Every verdict is gated on repeated evidence. Borderline cases raise violation levels quietly and alert staff — they never trigger punishment on their own.

## How it decides

1. **Measure** — every swing, hit and knockback is timed against tick-accurate server truth, adjusted for each player's ping.
2. **Repeat** — a single anomaly is noise. Evidence must repeat within a window before it means anything at all.
3. **Pause** — borderline cases raise violation levels quietly and alert staff.
4. **Decide** — when the evidence is overwhelming, *your* rules run: alert, kick, or the ban command you wrote. Not ours.

## Owner-controlled enforcement

TurboAC measures; you decide. By default it alerts your staff — automatic kicks or bans are opt-in, and the ban command itself is one you write. Start with staff alerts only, graduate to enforcement when you trust the evidence. Detection profiles (`conservative`, `standard`, `strict`, `omni`) move whole lanes between shadow and alert in one line.

## Fail-safe licensing

If the licensing server is unreachable, your server keeps enforcing on its cached license for days — protection never dies because a network hiccuped. If authority or quota is exhausted, the product degrades to evidence-only rather than hard-disabling or punishing on stale authority.

## Privacy

The licensing backend receives a 16-character installation-specific HMAC hash per player — never usernames, UUIDs, IPs, chat content, or hardware data. Detection evidence stays on your server.

## Quick start

```
1. Download TurboAC-x.y.z.jar from the latest release
2. Drop it and PacketEvents into plugins/
3. Paste your license key into plugins/TurboAC/config.yml
4. Restart
```

No key yet? [Start a 3-day Pro trial](https://turboac-storefront.pages.dev/) — no card, one click with Discord. Without a key the plugin runs in evaluation mode: detection and evidence review work, staff alerts and enforcement stay off.

Full guide: [docs/installation.md](docs/installation.md) · Configuration: [docs/configuration.md](docs/configuration.md) · Commands: [docs/commands.md](docs/commands.md) · FAQ: [docs/faq.md](docs/faq.md)

## Requirements

- Paper **26.2+**
- [PacketEvents](https://github.com/retrooper/packetevents) plugin
- A license key for alerts and enforcement (free trial available)

---

<p align="center"><em>Evidence first. Enforcement second.</em></p>
