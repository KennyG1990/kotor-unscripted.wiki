[Player2 API](https://github.com/KennyG1990/kotor-unscripted/wiki/Player2-API) · [OpenAPI schemas](https://raw.githubusercontent.com/wiki/KennyG1990/kotor-unscripted/Player2-OpenAPI.json)

## NPC operations

### `GET /v1/npc/games/{game_id}/npcs/responses`

Streamed responses for NPC chat messages NOTE: This endpoint streams responses, Swagger is unable to display this correctly, so instead, run the curl command from the snippet below with an added "-r" flag to see the streamed responses.

Operation ID `npc_chat_stream`

- Path parameter `game_id` (string, required)

| HTTP | Response |
|---|---|
| 200 | NpcApiChatResponse |

### `POST /v1/npc/games/{game_id}/npcs/spawn`

# Create AI NPC

Operation ID `create_ai_npc`

- Path parameter `game_id` (string, required)
- Request body `SpawnNPC`

| HTTP | Response |
|---|---|
| 200 | string |
| 404 | The NPC id provided does not exist in local storage |

### `POST /v1/npc/games/{game_id}/npcs/{npc_id}/chat`

# Send chat message to a specific AI NPC

Operation ID `npc_chat`

- Path parameter `game_id` (string, required)
- Path parameter `npc_id` (string, required)
- Request body `ChatRequest`

| HTTP | Response |
|---|---|
| 200 | Chat request successfully parsed and added to internal message queue |
| 404 | No schema |
| 429 | No schema |

### `POST /v1/npc/games/{game_id}/npcs/{npc_id}/kill`

# Remove AI NPC from client storage

Operation ID `kill_npc`

- Path parameter `game_id` (string, required)
- Path parameter `npc_id` (string, required)

| HTTP | Response |
|---|---|
| 200 | NPC successfully killed |
| 404 | NPC not found |
