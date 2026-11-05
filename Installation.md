# Installation

**English** | [Русский](Installation-RU)

## Requirements

- Minecraft Java Edition **26.3** server running Paper or a compatible Paper fork. Purpur is a Paper fork, but has not been tested separately.
- **PacketEvents 2.14.0**, the version used for testing.
- NahNoMinimap **0.5 beta**.

Older Minecraft versions are not currently supported. Support may be added on request.

## Install

1. Stop your server and back up its configuration.
2. Download PacketEvents for **Spigot/Paper** and put its JAR into the server's `plugins` folder.
3. Download NahNoMinimap from [Modrinth](https://modrinth.com/plugin/nnm) and put its JAR into the same folder.
4. Start the server. Check the console for `Enabling NahNoMinimap v0.5`.
5. Open `plugins/NahNoMinimap/config.yml` and edit the settings you need.
6. Run `/nm reload` from the console or an account with `nahnominimap.reload`.

To see customized client-side restriction messages, configure a [resource-pack provider](Resource-Packs) and rebuild and deliver its pack. Map restrictions and pack delivery are separate features.

If the plugin does not load, check the server version and startup errors in the console. See [Troubleshooting](FAQ-and-Troubleshooting).
