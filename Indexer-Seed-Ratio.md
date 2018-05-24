Indexer seed ratio/seed time is an **upcoming** feature in Sonarr that allows you to set a target seed ratio or time before a torrent gets removed from your client.

This feature only applies to torrent clients as Usenet downloads do not seed.

## Compatibility
Due to limited APIs in some clients, Sonarr is not able to its magic in all clients. Please see the table for compatibility with your client.

|       Client      | Seed Ratio | Seed Time  |
| :---------------: | :--------: | :--------: |
| Deluge            | Yes        | -          |
| Hadouken          | -          | -          |
| qBittorrent       | -          | -          |
| rTorrent          | -          | -          |
| Torrent Blackhole | -          | -          |
| Download Station  | -          | -          |
| Transmission      | Yes        | Idle Limit |
| uTorrent          | Yes        | Yes        |
| Vuze              | Yes        | Yes        |