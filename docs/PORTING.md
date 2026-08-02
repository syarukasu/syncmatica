# Forge 1.20.1 Port Notes

## Baseline

- Upstream repository: `sakura-ryoko/syncmatica`
- Upstream commit: `3d65fa4` (`1.20.1`)
- Syncmatica protocol version: `0.3.11`
- Minecraft: `1.20.1`
- Forge development target: `47.3.29`
- Java bytecode target: `17`
- Forgematica: `0.1.13-mc1.20.1`
- MaFgLib: `0.1.13-mc1.20.1`

## Implementation

The 1.20.1 upstream code already communicates through vanilla custom-payload packets and does not call Fabric API entrypoints. The port therefore keeps the packet protocol, context lifecycle, file format, paths, and synchronization logic unchanged.

Forge-specific changes are intentionally limited to:

1. replacing `fabric.mod.json` with `META-INF/mods.toml`;
2. registering `Syncmatica` with `@Mod`;
3. declaring both Mixin configurations through the Forge manifest;
4. targeting Java 17 and Forge 47.x in the build;
5. remapping the existing Yarn-named source to Forge runtime names;
6. declaring Forgematica and MaFgLib as exact client-side dependencies;
7. removing one duplicate Mixin configuration entry.

The output JAR does not bundle Forgematica, MaFgLib, Fabric Loader, or Fabric API.

## Distribution sides

Common and server lifecycle Mixins remain in `syncmatica.mixin.json`. Minecraft client Mixins use its `client` list. Forgematica integration Mixins are also client-only in `syncmatica.litematica_mixin.json`.

The Forge dependency entries for Forgematica and MaFgLib use `side = "CLIENT"`. A dedicated server consequently requires only Syncmatica, while a client fails early with a readable missing-dependency message instead of failing later during Mixin application.

## Validation

The following checks are part of the port completion criteria:

- `gradlew clean build` succeeds with Java 17 bytecode output;
- the regular and sources JARs are generated;
- `META-INF/mods.toml` is present in the regular JAR;
- `fabric.mod.json` is absent from the regular JAR;
- both Mixin configuration names are present in the manifest;
- the generated metadata contains the resolved Forge project version;
- dependency artifacts are not nested in the regular JAR.

Per project instructions, no Minecraft client or dedicated-server startup test is claimed here.

## Compatibility risk

The Forgematica integration targets concrete GUI and schematic-placement classes. A different Forgematica or MaFgLib version may change those targets even when Minecraft remains on 1.20.1. The exact dependency pins are therefore intentional and should only be widened after a build and runtime compatibility check.
