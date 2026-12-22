# Commands & Permissions

## `/ac` — staff commands

```
/ac <status|reload|debug <player>|confidence [player|off]|review|flags|confirm|dismiss|disable|enable|alerts|settings|hotupdate [name]>
```

| Command | What it does |
|---|---|
| `/ac status` | Plugin and licensing status |
| `/ac reload` | Reload `config.yml` without a restart |
| `/ac review` | Open the flag review viewer |
| `/ac flags` | List raised flags |
| `/ac confirm` / `/ac dismiss` | Staff verdicts on flags — dismissed flags stop counting toward enforcement |
| `/ac confidence [player\|off]` | Live evidence confidence display for a player |
| `/ac debug <player>` | Per-player diagnostic summary (check, VL, counts, ping — never detection internals) |
| `/ac alerts` | Mute/unmute staff alerts for yourself |
| `/ac settings` | In-game settings dialog (alert sound picker, detection profile) |
| `/ac manage` | Management dialog — switch the detection profile live |
| `/ac enable` / `/ac disable` | Toggle checking |
| `/ac hotupdate [name]` | Load hot-swap prototype modules — development feature, separate permission |

## Permissions

| Node | Default | What it grants |
|---|---|---|
| `turboac.admin` | op | All staff commands; includes the two below |
| `turboac.alerts` | op | See staff alert lines and hear flag sounds; receives the staff glyph pack |
| `turboac.review` | op | Flag review access |
| `turboac.hotupdate` | false | Hot-swap prototype modules — **not** included in `turboac.admin` |
| `turboac.exempt` | false | No TurboAC checks at all for this player. Ops do **not** get it by default, but a `*` permission grants it |
