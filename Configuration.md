# Configuration

Edit `plugins/NahNoMinimap/config.yml`, save it as UTF-8, then run `/nm reload`. The command reloads the configuration and language and updates online players. If the file has invalid YAML or an invalid supported setting, reload is rejected and the previous active settings remain in use; check the console for details.

`config-version` is managed by the plugin; leave it unchanged. `language` selects a JSON file in the `lang` folder. See [Languages](Languages).

## Global restrictions

Each supported blocking entry has a `blocked` value: `true` requests a restriction; `false` allows it at the global level.

```yaml
global:
  xaero-minimap:
    blocked: true
  journeymap:
    blocked: false
```

Available entries: `xaero-minimap`, `xaero-worldmap`, `diorama`, `journeymap`, `voxelmap` and `conflux-map`. See [Supported Mods](Supported-Mods) for the actual effect and version-specific limitations.

## Individual worlds

World settings are disabled by default. When enabled, a globally blocked mod stays blocked in every world. If it is allowed globally, a world can block it. Missing world or mod entries fall back to the global setting.

```yaml
global:
  journeymap:
    blocked: false
worlds:
  enabled: true
  world_nether:
    journeymap:
      blocked: true
```

In this example JourneyMap is allowed globally but restricted in `world_nether`. Use the world's exact server name; custom worlds can be added under `worlds`. A bypass permission can exempt an individual player.

## Alerts

```yaml
alerts:
  enabled: true
  maps:
    xaero-minimap: true
    xaero-worldmap: true
    journeymap: true
    voxelmap: true
    conflux-map: true
    wmap: true
    surveyor-framework: true
  chat: true
  console: true
  notify-on-rejoin: true
```

`enabled` controls alerts overall; `maps` selects which detections generate them. `chat` sends alerts to permitted online administrators, `console` logs them, and `notify-on-rejoin` controls whether a detection can be reported again after a player reconnects. Alerts are based on channel evidence, not a guarantee of active use. Diorama has no separate reliable alert in this version.

## Resource packs

```yaml
resource-pack:
  enabled: true
  provider: none
  rebuild-on-reload: false
```

`enabled` controls pack integration and the test-block name handling. In 0.5, `provider: none` means **automatic provider selection**, not manual-only mode. Explicit options are `itemsadder`, `nexo`, `craftengine` and `oraxen`. `rebuild-on-reload` requests a provider rebuild after `/nm reload` when generated files changed. See [Resource Packs](Resource-Packs) for the provider order and limitations.
