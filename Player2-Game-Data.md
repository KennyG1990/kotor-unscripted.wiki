[Player2 API](https://github.com/KennyG1990/kotor-unscripted/wiki/Player2-API) · [OpenAPI schemas](https://raw.githubusercontent.com/wiki/KennyG1990/kotor-unscripted/Player2-OpenAPI.json)

## Game Data operations

### `GET /v1/games/{game_id}/data/global`

Get global-scoped game data

Operation ID `get_global_game_data`

- Path parameter `game_id` (string, required)
- Query parameter `key` (string, required)

| HTTP | Response |
|---|---|
| 200 | object |
| 401 | The user must be authenticated in the Player2 App. |
| 402 | RequestError |
| 404 | object |
| 429 | Too many requests have been made to the server. |
| 500 | Internal server error |

### `PUT /v1/games/{game_id}/data/global`

Set global-scoped game data

Operation ID `set_global_game_data`

- Path parameter `game_id` (string, required)
- Request body `GameDataSetRequest`

| HTTP | Response |
|---|---|
| 200 | object |
| 401 | The user must be authenticated in the Player2 App. |
| 402 | RequestError |
| 403 | object |
| 409 | object |
| 429 | Too many requests have been made to the server. |
| 500 | Internal server error |

### `DELETE /v1/games/{game_id}/data/global`

Delete global-scoped game data

Operation ID `delete_global_game_data`

- Path parameter `game_id` (string, required)
- Query parameter `key` (string, optional)

| HTTP | Response |
|---|---|
| 200 | object |
| 401 | The user must be authenticated in the Player2 App. |
| 402 | RequestError |
| 403 | object |
| 404 | object |
| 429 | Too many requests have been made to the server. |
| 500 | Internal server error |

### `POST /v1/games/{game_id}/data/global/batch`

Batch global-scoped game data operations

Operation ID `batch_global_game_data`

- Path parameter `game_id` (string, required)
- Request body `GameDataBatchRequest`

| HTTP | Response |
|---|---|
| 200 | object |
| 401 | The user must be authenticated in the Player2 App. |
| 402 | RequestError |
| 403 | object |
| 409 | object |
| 429 | Too many requests have been made to the server. |
| 500 | Internal server error |

### `GET /v1/games/{game_id}/data/user`

Get user-scoped game data

Operation ID `get_user_game_data`

- Path parameter `game_id` (string, required)
- Query parameter `key` (string, required)

| HTTP | Response |
|---|---|
| 200 | object |
| 401 | The user must be authenticated in the Player2 App. |
| 402 | RequestError |
| 404 | object |
| 429 | Too many requests have been made to the server. |
| 500 | Internal server error |

### `PUT /v1/games/{game_id}/data/user`

Set user-scoped game data

Operation ID `set_user_game_data`

- Path parameter `game_id` (string, required)
- Request body `GameDataSetRequest`

| HTTP | Response |
|---|---|
| 200 | object |
| 401 | The user must be authenticated in the Player2 App. |
| 402 | RequestError |
| 409 | object |
| 429 | Too many requests have been made to the server. |
| 500 | Internal server error |

### `DELETE /v1/games/{game_id}/data/user`

Delete user-scoped game data

Operation ID `delete_user_game_data`

- Path parameter `game_id` (string, required)
- Query parameter `key` (string, optional)

| HTTP | Response |
|---|---|
| 200 | object |
| 401 | The user must be authenticated in the Player2 App. |
| 402 | RequestError |
| 404 | object |
| 429 | Too many requests have been made to the server. |
| 500 | Internal server error |

### `POST /v1/games/{game_id}/data/user/batch`

Batch user-scoped game data operations

Operation ID `batch_user_game_data`

- Path parameter `game_id` (string, required)
- Request body `GameDataBatchRequest`

| HTTP | Response |
|---|---|
| 200 | object |
| 401 | The user must be authenticated in the Player2 App. |
| 402 | RequestError |
| 409 | object |
| 429 | Too many requests have been made to the server. |
| 500 | Internal server error |
