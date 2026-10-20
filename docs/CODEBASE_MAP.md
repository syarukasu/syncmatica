# Syncmatica Forge 1.20.1 port codebase map

> **Navigation only.** このMapはCodex・LLM・reviewerの探索量を減らすためのindexです。仕様判断はREADME、CONFIG、PORTING、upstream protocol behaviorを使用します。

## 使い方

1. [`../AGENTS.md`](../AGENTS.md)を読む。
2. 下のTask routeを1つ選ぶ。
3. packet type、exchange type、placement UUID、file pathなど対象symbolから読む。
4. protocol trace/compile/runtime errorが示した場合だけscopeを広げる。

初期読込の対象外:

```text
build/**
.gradle/**
生成JAR / run directory / syncmatics data
全communication / 全exchange
全client integration
全resources
```

## 固定座標

```text
Upstream base       Syncmatica 0.3.11 / commit 3d65fa4
Minecraft           1.20.1
Forge               47.x
Java                17
Client deps         Forgematica + MaFgLib 0.1.13
Server deps         none beyond Forge/Syncmatica
Protocol/storage    upstream-compatible
```

## Task router

| Route | Task | Read first | Source scope | Verification scope |
| --- | --- | --- | --- | --- |
| `C0` | Port contract、dependency sides、license | `../README.md`, `PORTING.md`, `../CONFIG.md` | docs/build metadata中心 | build、server dist audit |
| `N1` | Packet types、feature negotiation、client/server managers | `PORTING.md`のnetwork節 | `communication`のmanager/message/packet対象だけ | handshake、old/new feature test |
| `X1` | Upload/download/update exchange state machine | protocol docs/対象Issue | `communication/exchange`の該当exchangeだけ | success/cancel/disconnect/duplicate test |
| `F1` | Server/client file storage、redirect、path、quota | `../CONFIG.md`, README storage paths | `FileStorage`, `RedirectFileStorage`, `IFileStorage`, storage caller | traversal/quota/restart tests |
| `P1` | Placement UUID、position、owner、manager state | README Usage | `ServerPlacement`, `ServerPosition`, `SyncmaticManager`, state classes | create/update/remove/restart |
| `S1` | Dedicated server lifecycle、permissions、player join/leave | README Dedicated server、`PORTING.md` | server event/manager/contextとnetwork server side | server-only load、multiplayer test |
| `C1` | Forgematica/MaFgLib GUI and placement integration | README Client requirements、`PORTING.md` | client/extended_core/Mixinの対象integrationだけ | client present/absent server dist test |
| `K1` | Config、quota、trusted-user deployment | `../CONFIG.md` | config parseとvalidation callerだけ | boundary values、reload/restart |
| `R1` | Forge metadata、Mixin config、lang/assets | README/PORTING metadata section | 対象resourcesだけ | resource/game load |
| `V1` | Build、Forge port packaging、upstream parity | `PORTING.md`, build files | `build.gradle`, `gradle.properties`, workflow/test | `clean build` |

## Class/package map

| Responsibility | Path |
| --- | --- |
| Forge mod entrypoint | `src/main/java/ch/endte/syncmatica/Syncmatica.java` |
| Shared runtime context | `src/main/java/ch/endte/syncmatica/Context.java` |
| Feature negotiation model | `src/main/java/ch/endte/syncmatica/Feature.java` |
| Placement manager | `src/main/java/ch/endte/syncmatica/SyncmaticManager.java` |
| Server placement state | `src/main/java/ch/endte/syncmatica/ServerPlacement.java` |
| Position data | `src/main/java/ch/endte/syncmatica/ServerPosition.java` |
| Local client state | `src/main/java/ch/endte/syncmatica/LocalLitematicState.java` |
| File storage | `src/main/java/ch/endte/syncmatica/FileStorage.java` |
| Storage interface | `src/main/java/ch/endte/syncmatica/IFileStorage.java` |
| Redirected storage | `src/main/java/ch/endte/syncmatica/RedirectFileStorage.java` |
| Communication managers/types | `src/main/java/ch/endte/syncmatica/communication` |
| Exchange state machines | `src/main/java/ch/endte/syncmatica/communication/exchange` |
| Forgematica integration | `src/main/java/ch/endte/syncmatica/extended_core`とclient/Mixin対象 |
| Forge metadata/resources | `src/main/resources` |

## Network flow

```text
connection / feature negotiation
-> PacketType + payload decode
-> sender/receiver state validation
-> exchange object
-> permission/quota/path validation
-> placement or file mutation
-> acknowledgement/failure/cleanup
```

不具合調査では最初にpacket type、direction、exchange phase、placement UUIDを特定する。全communication packageを読む必要はない。

## Storage/security negative cases

```text
../ or absolute path escape
oversized schematic / quota overflow
unknown or duplicate placement UUID
partial upload after disconnect
unexpected exchange phase/message order
unauthorized update/delete
client-only dependency on dedicated server
restart with persisted server files
```

file/network変更では該当negative caseを追加確認する。

## 文書の読み分け

| Need | Document |
| --- | --- |
| User requirements、storage paths、side dependencies | `../README.md` |
| Quota/security/config | `../CONFIG.md` |
| Fabric-to-Forge port decisionsとvalidation | `PORTING.md` |
| Build coordinates | `../build.gradle`, `../gradle.properties` |
| License/upstream | `../LICENSE`, README credits |

## 最小検証コマンド

```text
./gradlew clean build --no-daemon
```

server-side変更ではForgematica/MaFgLibなしのdedicated server、protocol変更ではclient/server両側、storage変更ではupload/download/restart/negative casesを実行する。

## 省トークン用prompt

```text
AGENTS.mdとdocs/CODEBASE_MAP.mdの<Route ID>だけを基準に作業する。
Task: <作業内容>
最初にpacket type / exchange / storage classを特定し、route外を読まない。
別scopeへ広げる場合はprotocol trace、compile error、再現結果を根拠として示す。
```
