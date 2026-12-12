[Player2 API](https://github.com/KennyG1990/kotor-unscripted/wiki/Player2-API) · [OpenAPI schemas](https://raw.githubusercontent.com/wiki/KennyG1990/kotor-unscripted/Player2-OpenAPI.json)

## Alternative API format operations

### `POST /v1/stt/whisper/audio/transcriptions`

Audio transcriptions

Operation ID `audio_transcriptions`

- Request body `inline`

| HTTP | Response |
|---|---|
| 200 | WhisperTranscriptionResponse |
| 400 | OpenAiError |
| 402 | OpenAiError |
| 413 | OpenAiError |
| 500 | OpenAiError |

### `POST /v1/stt/whisper/audio/translations`

Audio translations

Operation ID `audio_translations`


| HTTP | Response |
|---|---|
| 501 | OpenAiError |

### `GET /v1/stt/whisper/models`

Get models

Operation ID `get_models`


| HTTP | Response |
|---|---|
| 200 | OpenAiModelList |

### `GET /v1/stt/whisper/models/{model}`

Get model by id

Operation ID `get_model_by_id`

- Path parameter `model` (string, required)

| HTTP | Response |
|---|---|
| 200 | OpenAiModel |
| 404 | OpenAiError |

### `GET /v1/tts/eleven/models`

Get models

Operation ID `get_models`


| HTTP | Response |
|---|---|
| 200 | array |

### `POST /v1/tts/eleven/text-to-speech/{voice_id}`

Text to speech

Operation ID `text_to_speech`

- Path parameter `voice_id` (string, required)
- Query parameter `output_format` (['string', 'null'], optional)
- Query parameter `optimize_streaming_latency` (['string', 'null'], optional)
- Query parameter `enable_logging` (['boolean', 'null'], optional)
- Request body `ElevenLabsTtsRequest`

| HTTP | Response |
|---|---|
| 200 | inline |
| 500 | ElevenLabsError |

### `POST /v1/tts/eleven/text-to-speech/{voice_id}/stream`

Text to speech stream

Operation ID `text_to_speech_stream`

- Path parameter `voice_id` (string, required)
- Query parameter `output_format` (['string', 'null'], optional)
- Query parameter `optimize_streaming_latency` (['string', 'null'], optional)
- Query parameter `enable_logging` (['boolean', 'null'], optional)
- Request body `ElevenLabsTtsRequest`

| HTTP | Response |
|---|---|
| 200 | inline |
| 500 | ElevenLabsError |

### `GET /v1/tts/eleven/user`

Get user

Operation ID `get_user`


| HTTP | Response |
|---|---|
| 200 | UserInfoResponse |

### `GET /v1/tts/eleven/user/subscription`

Get user subscription

Operation ID `get_user_subscription`


| HTTP | Response |
|---|---|
| 200 | SubscriptionResponse |

### `GET /v1/tts/eleven/voices`

Get voices

Operation ID `get_voices`


| HTTP | Response |
|---|---|
| 200 | VoicesResponse |
| 500 | ElevenLabsError |

### `GET /v1/tts/eleven/voices/settings/default`

Get voices settings default

Operation ID `get_voices_settings_default`


| HTTP | Response |
|---|---|
| 200 | ElevenLabsVoiceSettings |

### `GET /v1/tts/eleven/voices/{voice_id}`

Get voice by id

Operation ID `get_voice_by_id`

- Path parameter `voice_id` (string, required)

| HTTP | Response |
|---|---|
| 200 | ElevenLabsVoice |
| 500 | ElevenLabsError |

### `GET /v1/tts/eleven/voices/{voice_id}/settings`

Get voice settings

Operation ID `get_voice_settings`

- Path parameter `voice_id` (string, required)

| HTTP | Response |
|---|---|
| 200 | ElevenLabsVoiceSettings |
