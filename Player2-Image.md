[Player2 API](https://github.com/KennyG1990/kotor-unscripted/wiki/Player2-API) · [OpenAPI schemas](https://raw.githubusercontent.com/wiki/KennyG1990/kotor-unscripted/Player2-OpenAPI.json)

## Image operations

### `POST /v1/image/edit`

Edit an image using AI

Operation ID `image_edit`

- Request body `ImageEditRequest`

| HTTP | Response |
|---|---|
| 200 | object |
| 400 | object |
| 401 | The user must be authenticated in the Player2 App. |
| 402 | RequestError |
| 422 | object |
| 429 | Too many requests have been made to the server. |
| 500 | Internal server error |

### `POST /v1/image/generate`

Generate an image from a text prompt

Operation ID `image_generate`

- Request body `ImageGenerateRequest`

| HTTP | Response |
|---|---|
| 200 | object |
| 401 | The user must be authenticated in the Player2 App. |
| 402 | RequestError |
| 403 | object |
| 429 | Too many requests have been made to the server. |
| 500 | Internal server error |
