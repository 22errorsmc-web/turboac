# Frequently asked questions

**What does TurboAC require to run?**
A Paper 26.2+ server, the PacketEvents plugin, and your license key in `config.yml`. No database or proxy to set up. Both jars go into `plugins/` like anything else you already run.

**Does TurboAC ban players automatically?**
Only if you tell it to. By default it alerts your staff and raises violation levels. Automatic kicks or bans are opt-in settings, and the ban command itself is one you write — TurboAC never hard-codes a punishment you did not choose.

**What happens if the licensing server is unreachable?**
Nothing bad. Your server keeps enforcing on its cached license for days — the exact grace window depends on your plan — while it retries in the background. Players never notice.

**What happens if I go over my daily request quota?**
The dashboard warns you well before the cap. If you hit it, protection degrades softly — never a mid-match shutdown — and you can upgrade plans instantly without changing keys.

**What exactly counts as a request?**
One request is one licensing verification heartbeat from your server — not one per player action. Even busy servers fit comfortably inside their plan because verification happens on a slow timer, not per swing.

**What player data leaves my server?**
The minimum needed to verify your license: server identity, version, and usage counts, plus a 16-character installation-specific HMAC hash per player — never usernames, UUIDs, IPs, chat content, or hardware data. Detection evidence stays on your server unless you explicitly enable reporting.

**How do I receive my license key after purchase?**
The moment PayPal confirms, your key appears on the confirmation page — masked on screen, copyable with one click. It is also in your dashboard, and renewing extends the same key.

**Can I cancel or get a refund?**
There is no subscription — each payment covers 30 days, so canceling means simply not renewing. If something is genuinely broken on our side, message us on [Discord](https://discord.gg/dG2bYSUJG2) and we make it right.

**Is there a trial?**
Yes — a 3-day Pro trial, no card. One per Discord account. [Start here](https://turboac-storefront.pages.dev/).
