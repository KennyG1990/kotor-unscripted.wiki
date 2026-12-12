[Player2 API](https://github.com/KennyG1990/kotor-unscripted/wiki/Player2-API) · [OpenAPI schemas](https://raw.githubusercontent.com/wiki/KennyG1990/kotor-unscripted/Player2-OpenAPI.json)

## STT operations

### `GET /v1/stt/language`

Get current speech to text language

Operation ID `get_language`


| HTTP | Response |
|---|---|
| 200 | object |
| 401 | The user must be authenticated in the Player2 App. |
| 402 | RequestError |
| 429 | Too many requests have been made to the server. |
| 500 | Internal server error |

### `POST /v1/stt/language`

Set speech to text language

Operation ID `set_language`

- Request body `SetLanguageRequest`

| HTTP | Response |
|---|---|
| 200 | No schema |
| 400 | object |
| 401 | The user must be authenticated in the Player2 App. |
| 402 | RequestError |
| 429 | Too many requests have been made to the server. |
| 500 | Internal server error |

### `GET /v1/stt/languages`

List available languages for speech to text

Operation ID `list_languages`


| HTTP | Response |
|---|---|
| 200 | object |
| 401 | The user must be authenticated in the Player2 App. |
| 402 | RequestError |
| 429 | Too many requests have been made to the server. |
| 500 | Internal server error |

### `POST /v1/stt/start`

Start speech to text

Operation ID `start_speech_to_text`

- Request body `StartSpeechToTextRequest`

| HTTP | Response |
|---|---|
| 200 | No schema |
| 401 | The user must be authenticated in the Player2 App. |
| 402 | RequestError |
| 409 | object |
| 429 | Too many requests have been made to the server. |
| 500 | Internal server error |
| 503 | object |

### `POST /v1/stt/stop`

Stop speech to text

Operation ID `stop_speech_to_text`


| HTTP | Response |
|---|---|
| 200 | object |
| 401 | The user must be authenticated in the Player2 App. |
| 402 | RequestError |
| 404 | object |
| 429 | Too many requests have been made to the server. |
| 500 | Internal server error |
| 503 | object |
