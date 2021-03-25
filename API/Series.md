**Endpoint: "/series"**

## GET ##

##### Summary #####
Returns all series in your collection

##### Parameters ######

*None*

##### Returns JsonArray ######

```JSON
[
  {
    "title": "Marvel's Daredevil",
    "alternateTitles": [{
      "title": "Daredevil",
      "seasonNumber": -1
    }],
    "sortTitle": "marvels daredevil",
    "seasonCount": 2,
    "totalEpisodeCount": 26,
    "episodeCount": 26,
    "episodeFileCount": 26,
    "sizeOnDisk": 79282273693,
    "status": "continuing",
    "overview": "Matt Murdock was blinded in a tragic accident as a boy, but imbued with extraordinary senses. Murdock sets up practice in his old neighborhood of Hell's Kitchen, New York, where he now fights against injustice as a respected lawyer by day and as the masked vigilante Daredevil by night.",
    "previousAiring": "2016-03-18T04:01:00Z",
    "network": "Netflix",
    "airTime": "00:01",
    "images": [{
      "coverType": "fanart",
      "url": "/sonarr/MediaCover/7/fanart.jpg?lastWrite=636072351904299472",
      "remoteUrl": "https://artworks.thetvdb.com/banners/fanart/original/example.jpg"
      
    },
    {
      "coverType": "banner",
      "url": "/sonarr/MediaCover/7/banner.jpg?lastWrite=636071666185812942",
      "remoteUrl": "https://artworks.thetvdb.com/banners/graphical/example.jpg"
    },
    {
      "coverType": "poster",
      "url": "/sonarr/MediaCover/7/poster.jpg?lastWrite=636071666195067584",
      "remoteUrl": "https://artworks.thetvdb.com/banners/posters/example.jpg"
    }],
    "seasons": [{
      "seasonNumber": 1,
      "monitored": false,
      "statistics": {
        "previousAiring": "2015-04-10T04:01:00Z",
        "episodeFileCount": 13,
        "episodeCount": 13,
        "totalEpisodeCount": 13,
        "sizeOnDisk": 22738179333,
        "percentOfEpisodes": 100.0
      }
    },
    {
      "seasonNumber": 2,
      "monitored": false,
      "statistics": {
        "previousAiring": "2016-03-18T04:01:00Z",
        "episodeFileCount": 13,
        "episodeCount": 13,
        "totalEpisodeCount": 13,
        "sizeOnDisk": 56544094360,
        "percentOfEpisodes": 100.0
      }
    }],
    "year": 2015,
    "path": "F:\\TV_Shows\\Marvels Daredevil",
    "profileId": 6,
    "languageProfileId": 1,
    "seasonFolder": true,
    "monitored": true,
    "useSceneNumbering": false,
    "runtime": 55,
    "tvdbId": 281662,
    "tvRageId": 38796,
    "tvMazeId": 1369,
    "firstAired": "2015-04-10T04:00:00Z",
    "lastInfoSync": "2016-09-09T09:02:49.4402575Z",
    "seriesType": "standard",
    "cleanTitle": "marvelsdaredevil",
    "imdbId": "tt3322312",
    "titleSlug": "marvels-daredevil",
    "certification": "TV-MA",
    "genres": ["Action",
    "Crime",
    "Drama"],
    "tags": [],
    "added": "2015-05-15T00:20:32.7892744Z",
    "ratings": {
      "votes": 461,
      "value": 8.9
    },
    "qualityProfileId": 6,
    "id": 7
  }
]
```

## GET/{id} ##

##### Summary #####
Returns the series with the matching ID or 404 if no matching series is found

##### Parameters ######

`id (int)`

##### Returns JsonObject ######

````JSON
{
    "title": "American Gods",
    "alternateTitles": [

    ],
    "sortTitle": "american gods",
    "seasonCount": 2,
    "totalEpisodeCount": 17,
    "episodeCount": 8,
    "episodeFileCount": 8,
    "sizeOnDisk": 26975751528,
    "status": "continuing",
    "overview": "Based on Neil Gaiman's 2001 novel of the same name, ex-convict Shadow Moon becomes the tr
aveling partner of a mysterious conman named Mr. Wednesday after his release from prison. He soon discover
s Mr. Wednesday is more than he seems and becomes embroiled in an epic conflict between Old Gods and New."
,
    "previousAiring": "2019-04-29T01:00:00Z",
    "network": "Starz",
    "airTime": "21:00",
    "images": [
        {
            "coverType": "fanart",
            "url": "/MediaCover/3/fanart.jpg?lastWrite=637099968740803150"
        },
        {
            "coverType": "banner",
            "url": "/MediaCover/3/banner.jpg?lastWrite=637102995903188600"
        },
        {
            "coverType": "poster",
            "url": "/MediaCover/3/poster.jpg?lastWrite=637099968762103380"
        }
    ],
    "seasons": [
        {
            "seasonNumber": 0,
            "monitored": false,
            "statistics": {
                "episodeFileCount": 0,
                "episodeCount": 0,
                "totalEpisodeCount": 1,
                "sizeOnDisk": 0,
                "percentOfEpisodes": 0.0
            }
        },
        {
            "seasonNumber": 1,
            "monitored": false,
            "statistics": {
                "episodeFileCount": 0,
                "episodeCount": 0,
                "totalEpisodeCount": 8,
                "sizeOnDisk": 0,
                "percentOfEpisodes": 0.0
            }
        },
        {
            "seasonNumber": 2,
            "monitored": true,
            "statistics": {
                "previousAiring": "2019-04-29T01:00:00Z",
                "episodeFileCount": 8,
                "episodeCount": 8,
                "totalEpisodeCount": 8,
                "sizeOnDisk": 26975751528,
                "percentOfEpisodes": 100.0
            }
        }
    ],
    "year": 2017,
    "path": "F:\\TV_Shows\\American Gods",
    "profileId": 6,
    "seasonFolder": true,
    "monitored": true,
    "useSceneNumbering": false,
    "runtime": 60,
    "tvdbId": 253573,
    "tvRageId": 28779,
    "tvMazeId": 3182,
    "firstAired": "2017-04-29T23:00:00Z",
    "lastInfoSync": "2019-12-01T17:35:41.103443Z",
    "seriesType": "standard",
    "cleanTitle": "americangods",
    "imdbId": "tt1898069",
    "titleSlug": "american-gods",
    "certification": "TV-MA",
    "genres": [
        "Action",
        "Adventure",
        "Fantasy",
        "Suspense"
    ],
    "tags": [

    ],
    "added": "2019-09-13T15:50:29.325136Z",
    "ratings": {
        "votes": 0,
        "value": 0.0
    },
    "qualityProfileId": 6,
    "id": 3
}
````

## POST ##

##### Summary #####
Adds a new series to your collection

##### Parameters ######

NOTE: if you do not add the required params, then the series wont function. some of these without the others can indeed make a "series". But it wont function properly in nzbdrone. 

Required:
`tvdbId (int)`
`title (string)`
`profileId (int)`
`titleSlug (string)`
`images (array)`
`seasons (array)` - See GET output for format

`path (string)` - full path to the series on disk
*or*
`rootFolderPath (string)` - full path will be created by combining the rootFolderPath with the series title

Optional:
`tvRageId (int)`
`seasonFolder (bool)`
`monitored (bool)`
`addOptions (object)`

`addOptions` is an object that contains three properties

- `ignoreEpisodesWithFiles`: Unmonitors any episodes with a file
- `ignoreEpisodesWithoutFiles`: Unmonitors any episodes without a file
- `searchForMissingEpisodes`: Searches for missing files after applying `ignoreEpisodesWithFiles` and `ignoreEpisodesWithoutFiles`

*Note*: If all episodes are unmonitored via the options above the season will be unmonitored (unless it is the latest season)

```
"addOptions":
{
  "ignoreEpisodesWithFiles": true,
  "ignoreEpisodesWithoutFiles": true,
  "searchForMissingEpisodes": false
}
```

It can be used to control which episodes Sonarr monitors after adding the series, ignoring episodes with and without files will only monitor future episodes.

##### Returns JsonObject ######

````JSON
{
    "title": "Archer (2009)",
    "seasons": [
      {
        "seasonNumber": 5,
        "monitored": true
      },
      {
        "seasonNumber": 4,
        "monitored": true
      },
      {
        "seasonNumber": 3,
        "monitored": true
      },
      {
        "seasonNumber": 2,
        "monitored": true
      },
      {
        "seasonNumber": 1,
        "monitored": true
      },
      {
        "seasonNumber": 0,
        "monitored": false
      }
    ],
    "path": "T:\\Archer (2009)",
    "profileId": 1,
    "seasonFolder": true,
    "monitored": true,
    "tvdbId": 110381,
    "tvRageId": 23354,
    "cleanTitle": "archer2009",
    "imdbId": "tt1486217",
    "titleSlug": "archer-2009",
    "id": 1
  }
````

## PUT ##

##### Summary #####
Update an existing series

##### Parameters ######

Required:
All parameters (you should perform a GET/{id} and submit the full body with the changes

##### Returns JsonObject ######

````JSON
{
  "title": "Archer (2009)",
  "seasonCount": 5,
  "episodeCount": 47,
  "episodeFileCount": 47,
  "status": "continuing",
  "overview": "At ISIS, an international spy agency, global crises are merely opportunities for its highly trained employees to confuse, undermine, betray and royally screw each other. At the center of it all is suave master spy Sterling Archer, whose less-than-masculine code name is \"Duchess.\" Archer works with his domineering mother Malory, who is also his boss. Drama revolves around Archer's ex-girlfriend, Agent Lana Kane and her new boyfriend, ISIS comptroller Cyril Figgis, as well as Malory's lovesick secretary, Cheryl.",
  "nextAiring": "2014-01-21T03:00:00Z",
  "network": "FX",
  "airTime": "7:00pm",
  "images": [
    {
      "coverType": "banner",
      "url": "/MediaCover/7/banner.jpg?lastWrite=635114443841234311"
    },
    {
      "coverType": "poster",
      "url": "/MediaCover/7/poster.jpg?lastWrite=635114443843262329"
    },
    {
      "coverType": "fanart",
      "url": "/MediaCover/7/fanart.jpg?lastWrite=635114443844822347"
    }
  ],
  "seasons": [
    {
      "seasonNumber": 5,
      "monitored": true
    },
    {
      "seasonNumber": 4,
      "monitored": true
    },
    {
      "seasonNumber": 3,
      "monitored": true
    },
    {
      "seasonNumber": 2,
      "monitored": true
    },
    {
      "seasonNumber": 1,
      "monitored": true
    },
    {
      "seasonNumber": 0,
      "monitored": false
    }
  ],
  "year": 0,
  "path": "T:\\Archer (2009)",
  "profileId": 1,
  "seasonFolder": true,
  "monitored": true,
  "useSceneNumbering": false,
  "runtime": 30,
  "tvdbId": 110381,
  "tvRageId": 23354,
  "firstAired": "2009-09-18T02:00:00Z",
  "lastInfoSync": "2014-01-17T05:10:23.253208Z",
  "seriesType": "standard",
  "cleanTitle": "archer2009",
  "imdbId": "tt1486217",
  "titleSlug": "archer-2009",
  "id": 1
}
````

## DELETE/{id} ##

##### Summary #####
Delete the series with the given ID

##### Parameters ######

Required:
`id (int)`

Optional:
`deleteFiles (bool)` - if true the series folder and all files will be deleted when the series is deleted

##### Returns JsonObject ######
````JSON
{}
````