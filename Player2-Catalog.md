[Player2 API](https://github.com/KennyG1990/kotor-unscripted/wiki/Player2-API) · [OpenAPI schemas](https://raw.githubusercontent.com/wiki/KennyG1990/kotor-unscripted/Player2-OpenAPI.json)

## Catalog operations

### `GET /v1/catalog/models`

List the Player2 model catalogue

Operation ID `list_catalog_models`

- Query parameter `kind` (['string', 'null'], optional)

| HTTP | Response |
|---|---|
| 200 | object |
| 400 | object |
| 401 | The user must be authenticated in the Player2 App. |
| 402 | RequestError |
| 429 | Too many requests have been made to the server. |
| 500 | Internal server error |
| 502 | object |
