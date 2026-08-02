# Syncmatica for Forge 1.20.1

Syncmatica shares Litematica placements and schematic files between players on a server. This branch ports Syncmatica 0.3.11 to Minecraft Forge 1.20.1 while retaining the original protocol and storage behavior.

## Requirements

### Client

- Minecraft 1.20.1
- Forge 47.x
- Syncmatica
- Forgematica 0.1.13-mc1.20.1
- MaFgLib 0.1.13-mc1.20.1

Forgematica and MaFgLib are client-only requirements. Their exact versions are declared deliberately because the integration uses their GUI and placement classes directly.

### Dedicated server

- Minecraft 1.20.1
- Forge 47.x
- Syncmatica

Forgematica and MaFgLib must not be installed solely for Syncmatica on a dedicated server.

## Usage

When both the client and server have Syncmatica installed, Forgematica gains controls for sharing, downloading, and updating synchronized placements. Clients can still connect normally to servers without Syncmatica, but synchronized placement controls are unavailable there.

Shared server files are stored under `syncmatics`. Downloaded client files are stored under `schematics/sync`.

Only run Syncmatica on servers where trusted users are allowed to upload schematic data. Server owners should review the quota configuration before broad deployment.

## Building

Use Java 17 and run:

```powershell
.\gradlew.bat clean build --no-daemon
```

The distributable JAR is written to `build/libs/syncmatica-1.20.1-0.3.11-forge.jar`.

## Port details

The port is based on upstream commit `3d65fa4` (`1.20.1`). It replaces Fabric metadata with Forge metadata, registers the mod through Forge, and preserves the original Mixin-based networking and lifecycle integration. See [docs/PORTING.md](docs/PORTING.md) for the exact technical scope and validation record.

## Credits and license

Syncmatica was created by nnnik and samipourquoi and is maintained by sakura-ryoko. The original project is available at <https://github.com/sakura-ryoko/syncmatica>.

This port remains available under CC0-1.0. Forgematica and MaFgLib are separate LGPLv3 projects and are not bundled in the output JAR.
