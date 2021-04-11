## **Note: this is the Legacy v2 Wiki. The new V3 Wiki can be found at [the Servarr Wiki](https://wiki.servarr.com/Sonarr).**

Indexer seed ratio/time is a feature in Sonarr that allows you to set a target seed ratio or time when the torrent is sent to the client, to allow finer control of when a torrent gets removed. 

## Compatibility
Sonarr is only able to set the seed ratio/time on clients that support setting this value via their API when the torrent is added. See the table below for client compatibility.

| Client            | Ratio      | Time       |
| ----------------- | :--------: | :--------: |
| Deluge            | Yes        | -          |
| Hadouken          | -          | -          |
| qBittorrent       | Yes        | Yes        |
| rTorrent          | -          | -          |
| Torrent Blackhole | -          | -          |
| Download Station  | -          | -          |
| Transmission      | Yes        | Idle Limit <sup>[1]</sup> |
| uTorrent          | Yes        | Yes        |
| Vuze              | Yes        | Yes        |

<sup>[1]</sup> _Transmission internally has an Idle Time check, but Sonarr compares it with the seeding time if the idle limit is set on a per-torrent basis. This is done as workaround to Transmission's api limitations._