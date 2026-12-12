[Player2 API](https://github.com/KennyG1990/kotor-unscripted/wiki/Player2-API) · [OpenAPI schemas](https://raw.githubusercontent.com/wiki/KennyG1990/kotor-unscripted/Player2-OpenAPI.json)

## System operations

### `GET /v1/health`

Get health status

Operation ID `health`


| HTTP | Response |
|---|---|
| 200 | object |
| 401 | The user must be authenticated in the Player2 App. |
| 402 | RequestError |
| 429 | Too many requests have been made to the server. |
| 500 | Internal server error |

### `GET /v1/joules`

Get user joules

Operation ID `get_joules`


| HTTP | Response |
|---|---|
| 200 | object |
| 401 | The user must be authenticated in the Player2 App. |
| 402 | RequestError |
| 429 | Too many requests have been made to the server. |
| 500 | Internal server error |

### `POST /v1/login/web/{game_client_id}`

Login the user to game for web api access

Operation ID `login_to_web`

- Path parameter `game_client_id` (string, required)

| HTTP | Response |
|---|---|
| 200 | object |
| 401 | The user must be authenticated in the Player2 App. |
| 402 | RequestError |
| 404 | object |
| 429 | Too many requests have been made to the server. |
| 500 | Internal server error |

### `GET /v1/selected_characters`

Get selected characters

Operation ID `selected_characters`


| HTTP | Response |
|---|---|
| 200 | object |
| 401 | The user must be authenticated in the Player2 App. |
| 402 | RequestError |
| 404 | object |
| 429 | Too many requests have been made to the server. |
| 500 | Internal server error |
