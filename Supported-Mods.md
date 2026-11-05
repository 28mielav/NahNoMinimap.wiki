# Supported mods

**English** | [Русский](Supported-Mods-RU)

NahNoMinimap communicates restrictions to supported clients and reports certain registered channels or packets. Support differs between mods; a notification is evidence of a channel, not proof of how a player used it.

| Mod | Restriction | Detection |
|---|---|---|
| Xaero's Minimap | Supported | Xaero minimap channel |
| Xaero's World Map | Supported | Xaero world map channel |
| Diorama | Supported | No separate reliable Diorama alert |
| JourneyMap | Supported | JourneyMap channels |
| VoxelMap | Supported | VoxelMap settings channel |
| Conflux Map | Full map restriction with Conflux Map 0.1.15 or newer; older versions receive partial radar restrictions | Conflux Map channels |
| WMap | No map restriction | Handshake alert |
| Surveyor Framework | No map restriction | Framework channel alert |

Surveyor Framework can be used by more than one mod. Its alert identifies the framework's channel; it does not identify a particular map or prove the map was opened. Diorama uses compatible Xaero channels for restriction, so those channels alone cannot reliably distinguish Diorama from Xaero mods.

## What the restrictions mean

The plugin uses the features available in supported clients. Exact behavior can differ with mod version, configuration and other installed mods. A modified client can ignore client-side restrictions or conceal identifying channels. NahNoMinimap is not a guarantee against every map or modified client.

The plugin does not disable ordinary Minecraft map items. [Resource Packs](Resource-Packs) explains the optional messages and presentation used for supported mods.

If a mod is missing or its behavior changes, report its name, version, Minecraft version, loader and steps to reproduce on the [issue tracker](https://github.com/28mielav/NahNoMinimap/issues).
