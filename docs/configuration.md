# Configuration

TurboAC's configuration lives in `plugins/TurboAC/config.yml`. Change values, then run `/ac reload`. Out-of-range values are logged and replaced by defaults.

The file is ordered the way you set up a server: licensing first, then detection, alerts, enforcement, Discord, and server operations. The **only required edit is `licensing.license-key`** — everything else ships with working defaults.

## Detection profiles

One line moves every check between shadow and alert:

| profile | velocity | jumpreset | reach | hitboxes | triggerbot | aimassist | nolungecooldown |
|---|---|---|---|---|---|---|---|
| `conservative` | alert | shadow | shadow | shadow | shadow | shadow | shadow |
| `standard` | alert | alert | shadow | shadow | shadow | shadow | shadow |
| `strict` | alert | alert | alert | alert | shadow | shadow | shadow |
| `omni` (default) | alert | alert | alert | alert | alert | alert | alert |

```yaml
detection-profile: omni
```

`omni` is the visibility-first launch default: every check reports, including the triggerbot/aimassist research lanes. Those lanes are still unvalidated — alerts are visibility, not proof — and enforcement stays off regardless. Pick a graduated profile if you only want mature lanes reporting.

**Modes** — shadow means log + review only, never alerted; alert means log + staff/Discord alerts. A profile can only move checks between shadow and alert, never enforce. An individual check's own `mode` pins it regardless of profile:

```yaml
checks:
  reach: { enabled: true, mode: inherit }   # inherit | off | shadow | alert
```

## How evidence becomes a flag

A check's detections become a **flag** — saved, reviewable with `/ac review`, alerted for alert-mode checks — once they happened in enough separate time windows:

```yaml
detection:
  window-seconds: 10        # detections inside one window count once
  windows-required: 3       # windows with detections needed for a flag
  span-seconds: 300         # windows older than this no longer count
  flag-cooldown-seconds: 0  # per-check re-flag cooldown
```

One burst cannot instantly become a flag: the first detection in a window contributes most of the confidence, repeated detections in the same window add only capped corroboration. Confidence decays during quiet periods. Shadow-mode checks make shadow flags — stored and reviewable, never alerted or punished.

## Alerts

```yaml
alerts:
  enabled: true
  theme: slipstream   # or custom
```

Staff with `turboac.alerts` see one compact line per failed check (rate-limited) and a FLAG line when a flag is raised. Lines show only the player, the check and counts — never detection internals. Hover for ping and time; click to open the flag viewer. `/ac alerts` mutes them per staff member.

The `custom` theme accepts MiniMessage templates with `{PREFIX} {PLAYER} {CHECK} {VL} {SHADOW} {ID} {MARK} {PROFILE}` placeholders. Player names are inserted as plain text and can never add formatting.

**Sounds** — one flag sound, no escalation ladder; shadow flags never play a sound:

```yaml
sounds:
  enabled: true
  sound: "block.note_block.pling"   # any valid Minecraft sound key
```

Pick in game with `/ac settings` (click to hear) or use the website sound picker.

## Enforcement — everything is off by default

```yaml
enforcement:
  enabled: false
  ban-hours: 24
  kicks-before-ban: 2
  kick-history-hours: 24
  ban-command: ""   # optional console command instead of the built-in timed ban
  velocity: { kick: false, kick-flags: 5, ban: false, ban-flags: 10, window-minutes: 30 }
  # ... same shape per check
```

TurboAC is shadow-first: enforcement is downstream of alert, alert is downstream of validation. Enable punishments only on lanes that have run in alert mode on your live server long enough to trust them.

The rules, exactly:

- Only flags raised while the check was in **alert** mode count — never shadow flags — and flags staff dismissed stop counting
- Per check: kick at `kick-flags` and temp-ban at `ban-flags` alert flags inside the sliding `window-minutes`
- A kick also becomes a temp-ban once the player has `kicks-before-ban` TurboAC kicks within `kick-history-hours`
- Bans are temporary (`ban-hours`) and go to the server's own ban list — `/pardon` works
- Players with `turboac.exempt` are never punished
- Every kick/ban is audited, logged and sent to the Discord webhook
- Offender messages stay generic — no check name, count or detail. `{DURATION}` and `{APPEAL}` are filled in
- `ban-command` placeholders: `{PLAYER}`, `{UUID}`, `{DURATION}`, `{HOURS}`, `{REASON}`, `{APPEAL}`; empty uses the built-in timed ban

## Discord webhook

```yaml
discord:
  webhook-url: ""               # paste a channel webhook URL to turn posts on
  include-player-names: false   # false = only the hashed player id is sent
  send-shadow-flags: false
  min-interval-seconds: 2
```

Mentions are always disabled. With `include-player-names: false`, player names never leave your server.

## Lag compensation

Tuned internals — leave alone unless support tells you otherwise. Checks pause during ping spikes, jitter, knockback processing, teleports and post-freeze packet bursts, and never judge players inside the join grace period. Pauses are capped so a client cannot stay exempt by holding back its replies.

## Staff glyph pack

```yaml
staff-pack:
  enabled: true
  url: ""   # empty = vendor-hosted versioned pack
```

A tiny font-only resource pack (custom dialog/alert artwork) pushed **only** to staff holding `turboac.alerts` — never to regular players. It stacks alongside your own server pack and degrades to plain-text ornaments for staff who decline the download.

## Update checks

```yaml
updates:
  enabled: true
  interval-hours: 6
```

The release manifest returns only JSON version metadata; the plugin notifies staff and console and **never downloads or installs anything by itself**.

## debug-internals — keep false on live servers

`debug-internals: false` means console lines, `/ac flags`, the Discord webhook and `/ac debug` show only check, VL, counts, timestamps and ping — never detection internals. Cheaters read logs, screenshots and pasted tickets; detection detail must not travel there. Setting it `true` is for false-positive analysis on a test server only. Evidence is always stored in the flag database either way.
