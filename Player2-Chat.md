[Player2 API](https://github.com/KennyG1990/kotor-unscripted/wiki/Player2-API) · [OpenAPI schemas](https://raw.githubusercontent.com/wiki/KennyG1990/kotor-unscripted/Player2-OpenAPI.json)

## Chat operations

### `POST /v1/chat/completions`

Chat completion

Operation ID `chat_completion`

- Request body `ChatCompletionRequest`

| HTTP | Response |
|---|---|
| 200 | object, SseStream |
| 400 | string |
| 401 | The user must be authenticated in the Player2 App. |
| 402 | string |
| 429 | string |
| 500 | Internal server error |
