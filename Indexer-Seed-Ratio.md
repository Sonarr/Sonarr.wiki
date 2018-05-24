Indexer seed ratio/seed time is an **upcoming** feature in Sonarr that allows you to set a target seed ratio or time before a torrent gets removed from your client.

This feature only applies to torrent clients as Usenet downloads do not seed.

## Compatibility
Due to limited APIs in some clients, Sonarr is not able to its magic in all clients. Please see the table for compatibility with your client.

X = Available  
O = Not available  
? = Unknown  

| Client | Seed ratio | Seed time |
| ---- | ---- | ---- |
| Deluge | <ul><li>[x]</li><li>[ ] item2</li></ul> | O |
| Hadouken | O | O |
| qBittorrent | O | O |
| rTorrent | O | O |
| Torrent Blackhole | O | O |
| Download Station | O | O |
| Transmission | X | X |
| uTorrent | X | X |
| Vuze | X | X |