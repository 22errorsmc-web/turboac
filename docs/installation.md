# Installation

## Requirements

- A **Paper 26.2+** server
- The **[PacketEvents](https://github.com/retrooper/packetevents)** plugin
- A TurboAC license key — [free 3-day Pro trial](https://turboac-storefront.pages.dev/), no card

## Steps

1. **Download** `TurboAC-x.y.z.jar` from the [latest release](https://github.com/22errorsmc-web/turboac/releases/latest).
2. **Drop both jars** — TurboAC and PacketEvents — into your server's `plugins/` folder.
3. **Start the server once** so TurboAC writes its default configuration to `plugins/TurboAC/config.yml`.
4. **Paste your license key** into `config.yml`:

   ```yaml
   licensing:
     license-key: "PASTE-YOUR-KEY-HERE"
   ```

   The license key is the only required edit — the endpoint and verification keys are baked into the plugin.

5. **Restart** (or use `/ac reload` if the server is already running).

## Verify it works

In the console during startup you should see:

```
Turbo AC x.y.z enabled
licensing: license verified
```

In game, as an operator:

```
/ac status
```

## No license key yet?

An empty `license-key` means **private-use evaluation mode**: no licensing thread and no network traffic. Detection and evidence review keep working, but staff alerts, Discord posts and enforcement stay off until a valid license key is configured. Nothing else needs touching to evaluate the detection quality.

## Updating

Replace the jar with the newer release and restart. Your `config.yml` carries forward — new options appear with their defaults, and unknown legacy sections load silently.

## Getting a key

- **Trial**: [turboac-storefront.pages.dev](https://turboac-storefront.pages.dev/) — sign in with Discord, the key appears immediately. One 3-day Pro trial per Discord account.
- **Purchase**: plans are non-subscription 30-day PayPal payments. Renewing extends the same key by 30 days — nothing to reinstall, no key rotation.
