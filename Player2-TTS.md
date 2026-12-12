[Player2 API](https://github.com/KennyG1990/kotor-unscripted/wiki/Player2-API) · [OpenAPI schemas](https://raw.githubusercontent.com/wiki/KennyG1990/kotor-unscripted/Player2-OpenAPI.json)

## TTS operations

### `POST /v1/tts/speak`

Speak

Operation ID `speaks`

- Request body `SingleTextToSpeechRequest`

| HTTP | Response |
|---|---|
| 200 | object |
| 400 | object |
| 401 | The user must be authenticated in the Player2 App. |
| 402 | RequestError |
| 404 | object |
| 429 | Too many requests have been made to the server. |
| 500 | Internal server error |

### `POST /v1/tts/stop`

Stop speaking

Operation ID `stop_speaking`


| HTTP | Response |
|---|---|
| 200 | No schema |
| 401 | The user must be authenticated in the Player2 App. |
| 402 | RequestError |
| 429 | Too many requests have been made to the server. |
| 500 | Internal server error |

### `GET /v1/tts/voices`

List available voices

Operation ID `list_voices`


| HTTP | Response |
|---|---|
| 200 | object |
| 401 | The user must be authenticated in the Player2 App. |
| 402 | RequestError |
| 429 | Too many requests have been made to the server. |
| 500 | Internal server error |

### `GET /v1/tts/volume`

Get volume

Operation ID `get_volume`


| HTTP | Response |
|---|---|
| 200 | object |
| 401 | The user must be authenticated in the Player2 App. |
| 402 | RequestError |
| 429 | Too many requests have been made to the server. |
| 500 | Internal server error |

### `POST /v1/tts/volume`

Set volume

Operation ID `set_volume`

- Request body `SetVolumeRequest`

| HTTP | Response |
|---|---|
| 200 | No schema |
| 401 | The user must be authenticated in the Player2 App. |
| 402 | RequestError |
| 429 | Too many requests have been made to the server. |
| 500 | Internal server error |
