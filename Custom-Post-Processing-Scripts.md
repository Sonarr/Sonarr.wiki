If you're looking to trigger a custom script in your download client to tell Sonarr when to update, you can find more details here. Scripts are added to Sonarr via the *Connect* Settings page.

### Overview ###

Sonarr can execute a custom script when new episodes are imported or a series is renamed, depending on the which action occurred the parameters will be different. Parameters are passed to the script through environment variables (allowing for more flexibility in what we send to the script and not having to worry about a particular order).

### Environment Variables ###

##### On Grab #####

| Environment Variable | Details |
|---|---|
| sonarr_eventtype | Grab |
| sonarr_series_id | Internal ID of the series |
| sonarr_series_title | Title of the series |
| sonarr_series_tvdbid | TVDB ID for the series |
| sonarr_series_tvmazeid | TVMaze ID for the series |
| sonarr_series_imdb | IMDB ID for the series |
| sonarr_series_type | Type of the series, Anime, Daily or Standard |
| sonarr_release_episodecount | Number of episodes in the release |
| sonarr_release_seasonnumber | Season number from release |
| sonarr_release_episodenumbers | Comma separated list of episode numbers |
| sonarr_release_episodeairdates | Air date from original network |
| sonarr_release_episodeairdatesutc | Air Date with Time in UTC |
| sonarr_release_episodetitles | Pipe (`\|`) separated list of episode titles |
| sonarr_release_title | NZB/Torrent title |
| sonarr_release_indexer | Indexer where the release was grabbed |
| sonarr_release_size | Size of the release reported by the indexer |
| sonarr_release_quality | Quality name from Sonarr |
| sonarr_release_qualityversion | 1 is the default, 2 for proper, 3+ could be used for anime versions |
| sonarr_release_releasegroup | Release Group, will not be set if it is unknown |

##### On Download/On Upgrade #####

| Environment Variable | Details |
|---|---|
| eventtype | Download |
| isupgrade | `True` when an an existing file is upgraded, otherwise `False` |
| series_id | Internal ID of the series |
| series_title | Title of the series |
| series_path | Full path to the series |
| series_tvdbid | TVDB ID for the series |
| series_tvmazeid | TVMaze ID for the series |
| series_imdb | IMDB ID for the series |
| series_type | Type of the series, Anime, Daily or Standard |
| episodefile_id | Internal ID of the episode file |
| episodefile_relativepath | Path to the episode file relative to the series' path |
| episodefile_path | Full path to the episode file |
| episodefile_episodecount | Number of episodes in the episode file |
| episodefile_seasonnumber | Season number of episode file |
| episodefile_episodenumbers | Comma separated list of episode numbers |
| episodefile_episodeairdates | Air date from original network |
| episodefile_episodeairdatesutc | Air Date with Time in UTC |
| episodefile_episodetitles | Pipe (`\|`) separated list of episode titles |
| episodefile_quality | Quality name from Sonarr |
| episodefile_qualityversion | 1 is the default, 2 for proper, 3+ could be used for anime versions |
| episodefile_releasegroup | Release group, will not be set if it is unknown |
| episodefile_scenename | Original release name |
| episodefile_sourcepath | Full path to the episode file that was imported |
| episodefile_sourcefolder | Full path to the folder the episode file was imported from |
| deletedrelativepaths | Pipe (`\|`) separated list of files that were deleted to import this file |
| deletedpaths| Pipe (`\|`) separated list of full paths for files that were deleted to import this file |

##### On Rename #####

| Environment Variable | Details |
|---|---|
| eventtype | Rename |
| series_id | Internal ID of the series |
| series_title | Title of the series |
| series_path | Full path to the series |
| series_tvdbid | TVDB ID for the series |

### Arguments ###

Additional command line line arguments that are passed to your script, such as running your script through cmd.exe you would set the path to `cmd.exe` and the arguments to `/c C:\Path\to\script.bat`.

### Specific usage tips ###
#### PHP ####
The information from Sonarr will not be added to $_ENV as one might expect but should be included in the [$_SERVER variable](https://secure.php.net/manual/en/reserved.variables.server.php). A sample script to use this information to convert a file can be found [here](https://gist.github.com/karbowiak/7fb38d346e368edc9d1a).
#### PowerShell ####
Sample script using the Sonarr environment variables to create EDL files for all episodes is [here](https://gist.github.com/RedsGT/e1b5f28e7b5b81e1e45378151e73ba5c).  