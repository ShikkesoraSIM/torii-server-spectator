# torii-server-spectator

Real-time spectator, multiplayer, and matchmaking SignalR server fork maintained for [Torii](https://toriinova.com).

## Overview

Handles live spectator streams, multiplayer rooms, and matchmaking state in coordination with `torii-server` over an internal shared-interop channel.

## Environment Variables

| Envvar name | Description | Default value |
|:---|:---|:---|
| `SAVE_REPLAYS` | Whether to save received replay frames from clients to replay files (`1` to enable). | `""` (disabled) |
| `REPLAY_UPLOAD_THREADS` | Number of threads to use when uploading complete replays (must be positive). | `1` |
| `REPLAYS_PATH` | Local path to store complete replay files (`.osr`) when file storage is active. | `./replays/` |
| `S3_KEY` | Access key ID for S3-compatible replay storage. | `""` |
| `S3_SECRET` | Secret access key for S3-compatible replay storage. | `""` |
| `REPLAYS_BUCKET` | Bucket name for S3-compatible replay storage. | `""` |
| `TRACK_BUILD_USER_COUNTS` | Track connected client build counts in the database (`1` to enable). | `""` (disabled) |
| `CLIENT_CHECK_VERSION` | Validate whether connecting clients are on a supported build (`1` to enable). | `""` (disabled) |
| `CLIENT_CHECK_VERSION_EXEMPT_GROUPS` | Comma-delimited user group IDs exempt from client version checks. | `""` |
| `SERVER_PORT` | Port the server listens on for incoming connections. | `80` |
| `REDIS_HOST` | Connection string to the backend Redis instance. | `localhost` |
| `DD_AGENT_HOST` | Hostname for optional Datadog metrics agent. | `localhost` |
| `DB_HOST` | Hostname for the Torii MySQL instance. | `localhost` |
| `DB_PORT` | Port for the Torii MySQL instance. | `3306` |
| `DB_USER` | Database username for the Torii MySQL instance. | `osuweb` |
| `SENTRY_DSN` | Optional Sentry DSN for error reporting. | `null` |
| `SHARED_INTEROP_DOMAIN` | Root URL of the `torii-server` instance receiving shared interop requests. | `http://localhost:80` |
| `SHARED_INTEROP_SECRET` | Shared secret matching `SHARED_INTEROP_SECRET` in `torii-server`. | `null` (required) |
| `BANCHO_BOT_USER_ID` | System bot user ID matching the backend database. | `3` |
| `MATCHMAKING_ROOM_ROUNDS` | Number of rounds in a matchmaking room. | `5` |
| `MATCHMAKING_HEAD_TO_HEAD_IS_BESTOF` | Treat 1v1 matches as best-of matches ending early once decisive. | `true` |
| `MATCHMAKING_ALLOW_SKIP` | Allow players to skip matchmaking stages. | `false` |
| `MATCHMAKING_LOBBY_UPDATE_RATE` | Interval in seconds between matchmaking lobby updates. | `5` |
| `MATCHMAKING_QUEUE_UPDATE_RATE` | Interval in seconds between matchmaking queue updates. | `1` |
| `MATCHMAKING_QUEUE_BAN_DURATION` | Cooldown in seconds after declining a matchmaking invitation. | `60` |
| `MATCHMAKING_POOL_SIZE` | Number of beatmaps per matchmaking room pool. | `50` |

## License & Attribution

This repository is licensed under the **MIT License** (see `LICENCE` and `THIRD_PARTY_LICENCES`). All upstream copyright notices and third-party attributions are preserved in full.

> Torii is an independent community project and is not affiliated with, endorsed by, or sponsored by ppy Pty Ltd or any third-party rhythm game.
