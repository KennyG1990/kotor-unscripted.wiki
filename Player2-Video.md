[Player2 API](https://github.com/KennyG1990/kotor-unscripted/wiki/Player2-API) · [OpenAPI schemas](https://raw.githubusercontent.com/wiki/KennyG1990/kotor-unscripted/Player2-OpenAPI.json)

## Video operations

### `POST /v1/video/generate`

Generate a video from a text prompt

Operation ID `video_generate`

- Request body `VideoGenerateRequest`

| HTTP | Response |
|---|---|
| 200 | object |
| 400 | object |
| 401 | The user must be authenticated in the Player2 App. |
| 402 | RequestError |
| 403 | object |
| 429 | Too many requests have been made to the server. |
| 500 | Internal server error |

### `POST /v1/video/generate_from_image`

Generate a video from an image and text prompt

Operation ID `video_generate_from_image`

- Request body `VideoGenerateFromImageRequest`

| HTTP | Response |
|---|---|
| 200 | object |
| 400 | object |
| 401 | The user must be authenticated in the Player2 App. |
| 402 | RequestError |
| 403 | object |
| 429 | Too many requests have been made to the server. |
| 500 | Internal server error |

### `GET /v1/video/job/{job_id}`

Get video generation job status

Operation ID `video_get_job`

- Path parameter `job_id` (string, required)

| HTTP | Response |
|---|---|
| 200 | object |
| 401 | The user must be authenticated in the Player2 App. |
| 402 | RequestError |
| 404 | object |
| 429 | Too many requests have been made to the server. |
| 500 | Internal server error |
