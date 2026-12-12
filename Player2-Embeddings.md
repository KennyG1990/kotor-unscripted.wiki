[Player2 API](https://github.com/KennyG1990/kotor-unscripted/wiki/Player2-API) · [OpenAPI schemas](https://raw.githubusercontent.com/wiki/KennyG1990/kotor-unscripted/Player2-OpenAPI.json)

## Embeddings operations

### `POST /v1/embeddings`

Create embeddings

Operation ID `embeddings`

- Request body `EmbeddingRequest`

| HTTP | Response |
|---|---|
| 200 | object |
| 400 | object |
| 401 | The user must be authenticated in the Player2 App. |
| 402 | RequestError |
| 429 | Too many requests have been made to the server. |
| 500 | Internal server error |
