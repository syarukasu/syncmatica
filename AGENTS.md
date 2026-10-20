# Syncmatica Forge 1.20.1 port agent entrypoint

このファイルはCodex・LLM・自動レビューが、protocol、file storage、client integrationを毎回すべて読み込まずに作業範囲を決めるための入口です。

## 最小読込手順

1. 最初に本書と [`docs/CODEBASE_MAP.md`](docs/CODEBASE_MAP.md) だけを読む。
2. MapのTask routeを1つ選び、そのrouteに記載された文書・package・直近testだけを開く。
3. packet/exchange問題はMessageType/PacketTypeと該当exchangeから、file問題はstorage classから読み始める。
4. compile error、protocol trace、再現結果が示した場合だけ隣接packageへ範囲を広げる。
5. 全communication、全exchange、全client integration、全resourcesの再帰読込を開始条件にしない。

## 固定契約

```text
Project                    Syncmatica 0.3.11 Forge port
Minecraft                  1.20.1
Loader                     Forge 47.x
Runtime Java               17
Client-only dependencies   Forgematica 0.1.13-mc1.20.1, MaFgLib 0.1.13-mc1.20.1
Dedicated server           Syncmatica only
Protocol/storage goal      preserve upstream behavior
License                    CC0-1.0
Development branch         forge-1.20.1
```

Client-only Forgematica/MaFgLib classesをdedicated serverでloadしません。serverへこれらをSyncmatica目的だけで要求しません。

Upstream protocol、feature negotiation、placement identity、schematic file transfer、server storage behaviorを無断変更しません。protocol changeが必要な場合はversion/feature compatibilityと旧client/server behaviorを明示します。

Upload dataはuntrusted inputとして扱います。path traversal、oversized payload、quota bypass、duplicate/partial transfer、permission bypassを許可しません。server ownerのquota/security設定を弱めません。

## 安全規則

- packet decode後、size/type/state/permissionをserver側で検証する。
- file pathはconfigured storage rootからescapeさせない。
- partial exchange/cancel/disconnectで一時fileやmanager stateを破損させない。
- client-only classへの参照はdist-safe boundaryを維持する。
- placement UUID/owner/hash/state transitionを無断変更しない。
- build成功だけでcross-client protocol、upload/download、restart persistenceを検証済みと書かない。

## 編集規則

- port/lifecycle変更は [`docs/PORTING.md`](docs/PORTING.md) を先に確認する。
- config/quota変更は [`CONFIG.md`](CONFIG.md) とserver validationを同じ変更で確認する。
- protocol変更はmessage/packet/exchangeのsenderとreceiverを両方更新する。
- entrypoint、package、protocol/storage classの位置が変わる場合は `docs/CODEBASE_MAP.md` を更新する。

## 検証順

```text
./gradlew clean build --no-daemon
-> Forge dedicated server load without Forgematica/MaFgLib
-> client + server handshake
-> upload/download/update/delete
-> disconnect/restart/quota/path negative tests
```

compile/CIだけの結果をprotocol/runtime verifiedとして扱いません。
