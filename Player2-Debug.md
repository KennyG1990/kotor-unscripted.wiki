[Player2 API](https://github.com/KennyG1990/kotor-unscripted/wiki/Player2-API) · [OpenAPI schemas](https://raw.githubusercontent.com/wiki/KennyG1990/kotor-unscripted/Player2-OpenAPI.json)

## Debug operations

### `POST /v1/logs/upload`

Upload debug log file

Operation ID `ingest_upload`

- Query parameter `name` (string, required)
- Query parameter `tags` (string, optional)
- Query parameter `game_id` (string, required)
- Query parameter `description` (['string', 'null'], optional)
- Request body `string`

| HTTP | Response |
|---|---|
| 200 | IngestUploadResponse |
| 400 | Invalid request or binary content detected |
| 403 | Upload limit exceeded |
| 413 | File too large |
