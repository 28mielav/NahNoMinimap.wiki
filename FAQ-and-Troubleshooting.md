# FAQ and troubleshooting

**English** | [Русский](FAQ-and-Troubleshooting-RU)

## A map is still visible

First check which mod and version actually displays it: more than one map mod can be installed at the same time. Check [Supported Mods](Supported-Mods), `global`, the world settings and the player's bypass permissions. Reconnect after changing restrictions and test with one map mod at a time.

WMap and Surveyor Framework currently have alerts rather than map blocking. Conflux Map versions before 0.1.15 have partial restrictions. Modified clients can ignore client-side restrictions, and the plugin cannot promise to block every map.

## I don't see an alert

Check `alerts.enabled`, `alerts.maps`, and `alerts.chat` or `alerts.console`. For chat alerts, check the recipient's individual alert permission or wildcard, including explicit denials. A player with `nahnominimap.alert-exempt` is excluded from alerts. A client that does not announce a recognizable channel cannot be reliably identified this way; Diorama does not have a separate reliable alert.

## The block message is missing or unchanged

Check the selected language and its `blocked` text. If the message depends on a resource pack, confirm integration is enabled, rebuild the correct provider's pack and ensure the client receives and accepts it. Check for other packs overriding the same language keys. See [Resource Packs](Resource-Packs) and [Languages](Languages).

## World settings don't take effect

Set `worlds.enabled: true` and use the exact server world name. A global `blocked: true` takes priority over a world setting. Set the global value to `false` if you want to block that map only in selected worlds.

## Does an alert prove a player opened a map?

No. It reports a recognized channel registration or packet. Shared channels can also be used by multiple mods. Review the evidence before taking action.

## Getting help

Open an [issue](https://github.com/28mielav/NahNoMinimap/issues) with your server software and Minecraft version, NahNoMinimap version, mod name and version, relevant configuration, and steps to reproduce. Remove passwords, tokens and personal data from logs before sharing them.
