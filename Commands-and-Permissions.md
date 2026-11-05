# Commands and permissions

**English** | [Русский](Commands-and-Permissions-RU)

## Reload

Run `/nahnominimap reload` or `/nm reload` after changing the configuration or language files. Reload requires `nahnominimap.reload`, which operators have by default. A player receives the result in the action bar; the console receives it in the console.

## Bypass restrictions

Bypass permissions are **not granted to operators by default**. Give an individual permission for a particular map, or use `nahnominimap.bypass.*` to bypass all supported restrictions:

| Permission | Restriction bypassed |
|---|---|
| `nahnominimap.bypass.xaero-minimap` | Xaero's Minimap |
| `nahnominimap.bypass.xaero-worldmap` | Xaero's World Map |
| `nahnominimap.bypass.diorama` | Diorama |
| `nahnominimap.bypass.journeymap` | JourneyMap |
| `nahnominimap.bypass.voxelmap` | VoxelMap |
| `nahnominimap.bypass.conflux-map` | Conflux Map |
| `nahnominimap.bypass.*` | All of the above |

An explicitly denied individual permission takes priority over the wildcard. For example, a permissions plugin can grant the wildcard and deny one map's bypass permission.

With LuckPerms, for example:

```text
/lp user PlayerName permission set nahnominimap.bypass.xaero-minimap true
```

## Alert permissions

Operators receive the individual map alerts by default. Grant `nahnominimap.alert.*` to receive all supported map alerts, or grant the individual permissions:

```text
nahnominimap.alert.xaero-minimap
nahnominimap.alert.xaero-worldmap
nahnominimap.alert.journeymap
nahnominimap.alert.voxelmap
nahnominimap.alert.conflux-map
nahnominimap.alert.wmap
nahnominimap.alert.surveyor-framework
```

An explicit denial of an individual alert permission takes priority over the wildcard. Alerts also need to be enabled in the configuration. `nahnominimap.alert-exempt` prevents alerts about the player who holds it; it does not bypass map restrictions.

See [Configuration](Configuration) for the alert switches and world rules.
