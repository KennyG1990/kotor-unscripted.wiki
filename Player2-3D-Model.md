[Player2 API](https://github.com/KennyG1990/kotor-unscripted/wiki/Player2-API) · [OpenAPI schemas](https://raw.githubusercontent.com/wiki/KennyG1990/kotor-unscripted/Player2-OpenAPI.json)

## 3D Model operations

### `POST /v1/model3d/generate_from_image`

Generate a 3D model from an image

Operation ID `model3d_generate_from_image`

- Request body `string`

| HTTP | Response |
|---|---|
| 200 | Job created successfully |
| 401 | Unauthenticated |
| 402 | Insufficient credits |
| 500 | Internal server error |

### `GET /v1/model3d/job/{job_id}`

Get 3D model generation job status

Operation ID `model3d_get_job`

- Path parameter `job_id` (string, required)

| HTTP | Response |
|---|---|
| 200 | Job status retrieved |
| 401 | Unauthenticated |
| 404 | Job not found |
| 500 | Internal server error |
