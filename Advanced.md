# General
By using feature flags in the `appsettings.json`, you can turn on some features disabled by default. 
```
  ...
  "FeatureManagement": {
    "BannerEndpoint": true,
    "StatisticsController": true
  }
  ...
```

## Banner Endpoint
Turning this on enables the `/banner` endpoint, which will return a SVG file with the current lobby information, which can then be displayed in your osu!'s me page for example. It will attempt to load a template, called `banner.svg` in the bot's root directory, then replace some strings with the current information:
* `$NAME<id>` The lobby name
* `$MAP<id>` The map name
* `$BANNER<id>` The map banner, encoded in base64, you can just set an image's href to this.
* `$PLAYERS<id>` The current player count, example: `08/16`
The id is an number from 0-3, where 0 would be your first lobby and 3 is your 4th.

As for why I am not just converting HTML to SVG, making the process easier, I don't know. I was lazy for a gimmick. The template I am using can be downloaded from [here.](https://cdn.discordapp.com/attachments/848666179019079712/1124046405665824798/sample-banner.svg)

## StatisticsController
Enables the `/api/statistics` endpoint, which will return current statistics about the bot in JSON format, see below. This could then be used for example a status page. 
```
{
  "isConnected": true,
  "totalPlayers": 55,
  "mapViolations": 176,
  "hostSkipCount": 5,
  "messagesReceived": 94191,
  "messagesSent": 15276,
  "gamesPlayed": 1051,
  "gamesAborted": 11,
  "totalApiRequests": 1292,
  "totalApiErrors": 2,
  "lobbies": [
    {
      "name": "",
      "players": 15,
      "gamesPlayed": 299,
      "gamesAborted": 4,
      "mapViolations": 66,
      "hostSkipCount": 1
    },
    ...
  ]
}
