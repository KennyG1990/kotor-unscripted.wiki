**Local API snapshot · 12 December 2026**

Player2 Developer API 0.1.0 · OpenAPI 3.1.0 · 48 paths · 54 operations · 94 schemas

[Download the OpenAPI JSON](https://raw.githubusercontent.com/wiki/KennyG1990/kotor-unscripted/Player2-OpenAPI.json) · [Live local explorer](http://127.0.0.1:4315/docs/)

## Connect KotOR to Player2

1. Start the Player2 app and sign in. Read the port from `%APPDATA%/game.player2.client/api.port` on Windows. The default is `4315`. Use `127.0.0.1` on the machine running the app.
2. Send the **Game Client ID** for KotOR: Unscripted in the `player2-game-key` header on every local Player2 request. Keep it out of prompt text. Never forward these headers to another model provider.
3. During active use, call `GET /v1/health` every 60 seconds. A successful response includes `client_version`. Health does not run a model or establish that a particular prompt earned credit.
4. Send messages to `POST /v1/chat/completions`. A stable optional `player2-resource` identifies a feature, such as `sandbox`. A named AI profile uses `/<profile>/v1/...` and controls model selection itself.

### Example prompt request

Sending this request can consume credits. The example uses a placeholder for the game registration.

```http
POST /v1/chat/completions HTTP/1.1
Host: 127.0.0.1:4315
Content-Type: application/json
player2-game-key: <game-client-id>
player2-resource: sandbox

{"messages":[{"role":"user","content":"Where is the boarding ramp?"}],"stream":false}
```

If the app returns `401`, check sign-in. For `402`, check credits. For `429`, wait before retrying. A connection failure can mean that the port changed.

## Operations by topic

These are capabilities the app advertises. KotOR uses a subset.

| Topic | Operations |
|---|---:|
| [3D Model](https://github.com/KennyG1990/kotor-unscripted/wiki/Player2-3D-Model) | 2 |
| [Alternative API format](https://github.com/KennyG1990/kotor-unscripted/wiki/Player2-Alternative-API-format) | 13 |
| [Catalog](https://github.com/KennyG1990/kotor-unscripted/wiki/Player2-Catalog) | 1 |
| [Chat](https://github.com/KennyG1990/kotor-unscripted/wiki/Player2-Chat) | 1 |
| [Debug](https://github.com/KennyG1990/kotor-unscripted/wiki/Player2-Debug) | 1 |
| [Embeddings](https://github.com/KennyG1990/kotor-unscripted/wiki/Player2-Embeddings) | 1 |
| [Game Data](https://github.com/KennyG1990/kotor-unscripted/wiki/Player2-Game-Data) | 8 |
| [Image](https://github.com/KennyG1990/kotor-unscripted/wiki/Player2-Image) | 2 |
| [NPC](https://github.com/KennyG1990/kotor-unscripted/wiki/Player2-NPC) | 4 |
| [Profiles](https://github.com/KennyG1990/kotor-unscripted/wiki/Player2-Profiles) | 1 |
| [STT](https://github.com/KennyG1990/kotor-unscripted/wiki/Player2-STT) | 5 |
| [Sprite](https://github.com/KennyG1990/kotor-unscripted/wiki/Player2-Sprite) | 3 |
| [System](https://github.com/KennyG1990/kotor-unscripted/wiki/Player2-System) | 4 |
| [TTS](https://github.com/KennyG1990/kotor-unscripted/wiki/Player2-TTS) | 5 |
| [Video](https://github.com/KennyG1990/kotor-unscripted/wiki/Player2-Video) | 3 |

## Snapshot details

The export comes from the app’s [local OpenAPI definition](http://127.0.0.1:4315/v1/openapi.json). The JSON retains every operation, request and response schema. It omits examples including embedded media, replaces sample identifiers and shortens the overview. Use the live definition to compare a newer installation.

Original SHA-256 `fff3ac5380abaaca8c64593ee0c6902e7baaf18f401301d575af6a12fd2e07e9`

Export SHA-256 `96d7dbf7c5322281ec4d43e9886c034792188f40cc1b40dd77fe998c3d24867d`
