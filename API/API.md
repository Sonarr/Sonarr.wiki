## URL

All API endpoints are based off of `/api/v{version}/`. As in, if you access Sonarr via `http://localhost:8989`, the API root would be `http://localhost:8989/api/v3/`. You can also take the example `http://192.168.1.20:8989/sonarr/api/v3/`. 

The API Schema can be found here: https://sonarr.tv/docs/api/

All other items build after this.

**The legacy API root which can be found at `http://localhost:8989/api/` will be removed in future a Sonarr version.**

## Authentication

All requests made to the API endpoint require the API Key authentication using the `X-Api-Key` header or using the ```?apikey=``` query string:

```none
http://localhost:8989/api/v3/system/status?apikey=YOUR_API_KEY
```

Where:

1. `http://localhost:8989/api/v3/` is the main API Endpoint
1. `/system/status` would be the specific GET request, which can be submitted by the other commands.
1. `?apikey=${YOUR_API_KEY}` is required for requests against your Sonarr instance, and gets stuck here at the end.
1. There are other commands that request/require additional information, of which will be explained on those pages.

### API Key

- Can be accessed and reset via `Settings -> General` through the GUI 
- Also can be accessed via the `Config.xml` file, in the AppData Directory
- alpha-numeric (lower case)

## Dates & Times

- All dates/timestamps are `ISO-8601` formatted in UTC `2014-01-27T01:30:00Z`
- Episodes (and episode based endpoints, missing & calendar) also include the airdate in the original timezone for display purposes
- Date parameters should be `ISO-8601 UTC` dates to ensure proper handling by Sonarr

## Content Type

- All `POST/PUT` requests require all parameters to be JSON encoded in the body, unless otherwise noted.
- All `GET` requests will return a JSON encoded response

## Endpoints

- [[Calendar]]
- [[Command]]
- [[Diskspace]]
- [[Episode]]
- [[EpisodeFile]]
- [[History]]
- [[Images]]
- [[Wanted Missing]]
- [[Queue]]
- [[Parse]]
- [[Profile]]
- [[Quality-Profile]]
- [[Language-Profile]]
- [[Release]]
- [[Release/Push|Release-Push]]
- [[Rootfolder]]
- [[Series]]
- [[Series-Lookup]]
- [[System-Status]]
- [[System-Backup]]
- [[Tag]]

## EXAMPLES

### Powershell POST RescanSeries example
Post processing example to refresh the series.

```powershell
$sonarr_seriesid = $env:sonarr_series_id
$params = @{"name"="RescanSeries";"seriesId"="$sonarr_seriesid";} | ConvertTo-Json -Depth 100
Invoke-WebRequest -Uri http://SONARRIP:SONARRPORT/api/v3/command?apikey=SONARRAPIKEY -Method POST -Body $params
```

NOTE: Default "-Depth" of JSON conversion in PowerShell is set to 2, and many PUT/POST commands use objects that have children deeper than 2, which causes improper conversion on some objects without explicitly setting the Depth. It is a good practice to include it with a large number (100 used in example) to avoid any "500 Server Error" responses.

### Linux Curl missingEpisodeSearch example

A backlog search example which uses `curl` to instruct Sonarr to search and download all missing episodes.

```bash
curl -d '{name: "missingEpisodeSearch"}' -H "Content-Type: application/json" -X POST http://SONARRIP:SONARRPORT/api/v3/command?apikey=SONARRAPIKEY
```
