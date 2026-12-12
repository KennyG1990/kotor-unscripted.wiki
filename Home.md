## KotOR: Unscripted

### Player2 developer reference

The companion and dedicated server use the Player2 app on the player’s computer. To check your installed version, open [the local API explorer](http://127.0.0.1:4315/docs/) while the app is running. If Player2 chose a different port, use the number in `%APPDATA%/game.player2.client/api.port`.

The app expects the registered Game Client ID in `player2-game-key` on each request. During active play, send `GET /v1/health` once a minute. Send prompts to `POST /v1/chat/completions`.