[Player2 API](https://github.com/KennyG1990/kotor-unscripted/wiki/Player2-API) · [OpenAPI schemas](https://raw.githubusercontent.com/wiki/KennyG1990/kotor-unscripted/Player2-OpenAPI.json)

## Sprite operations

### `POST /v1/sprite/animate`

Animate a sprite

Operation ID `sprite_animate`

- Header parameter `Idempotency-Key` (string, required)
- Request body `SpriteAnimateRequest`

| HTTP | Response |
|---|---|
| 202 | SpriteAnimateJobAccepted |
| 400 | Invalid request or missing Idempotency-Key |
| 401 | Unauthenticated |
| 402 | Insufficient credits |
| 409 | Conflict — different job already exists for this idempotency key |
| 500 | Internal server error |

### `POST /v1/sprite/generate`

Generate a sprite image

Operation ID `sprite_generate`

- Request body `SpriteGenerateRequest`

| HTTP | Response |
|---|---|
| 200 | SpriteGenerateJobCreated |
| 401 | Unauthenticated |
| 402 | Insufficient credits |
| 500 | Internal server error |

### `GET /v1/sprite/job/{job_id}`

Get sprite job status

Operation ID `sprite_get_job`

- Path parameter `job_id` (string, required)

| HTTP | Response |
|---|---|
| 200 | SpriteJobData |
| 401 | Unauthenticated |
| 404 | Job not found |
| 500 | Internal server error |
