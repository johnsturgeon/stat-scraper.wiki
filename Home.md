# Rocket League BakkesMod Stat Scraper Plugin

## Overview

Run your own 'tracker' for Rocket League!  Track all your stats and display them on your own website.

This project contains two separate components:

1. A plugin for [BakkesMod](https://github.com/bakkesmodorg) using the BakkesModSDK [Installation Instructions](#)
2. A Web Server - [A docker container](https://hub.docker.com/repository/docker/johnofcamas/stat-scraper-web/general) 
 that runs a web server for viewing stats and mongo database for storing stats. [Installation Instructions](#)

## Plugin Description

**BakkesMod Plugin "Game / Stat Tracker"**

* Once installed it will run in the background and send live game data to the [Web Server](#)
This plugin will capture game data for 2v2 (more to come later) and send the data to your own database for long term tracking

### Events that trigger data send:

* Roster Change (player joins game or leaves)
* Score Change (any player's score changes)

### Payload (data sent)

Data is sent to the web server in `json` format

<details><summary>Click to reveal example JSON payload</summary>

```json
{
  "match_id": "CD6037F211EDB657B35CC186FAD22F24",
  "playlist_id": 11,
  "start_timestamp": 1677472383,
  "end_timestamp": 1677472870,
  "last_update_timestamp": 1677472863,
  "roster": [
    {
      "name": "ianman16",
      "bakkes_player_id": 477,
      "platform_id_string": "Epic|fbdd31a3dabc4d4a854bc99bc598c653|0",
      "team_num": 0,
      "score": 292,
      "goals": 1,
      "saves": 1,
      "assists": 0,
      "shots": 2,
      "mmr": 777.552001953125,
      "is_primary_player": false,
      "is_in_game": false,
      "skill_rank": {
        "tier": 12,
        "division": 0,
        "matches_played": 72
      }
    },
    {
      "name": "GoshDarnedHero",
      "bakkes_player_id": 478,
      "platform_id_string": "Steam|76561198218638349|0",
      "team_num": 1,
      "score": 625,
      "goals": 3,
      "saves": 0,
      "assists": 2,
      "shots": 4,
      "mmr": 791.7059936523438,
      "is_primary_player": true,
      "is_in_game": true,
      "skill_rank": {
        "tier": 12,
        "division": 1,
        "matches_played": 605
      }
    },
    {
      "name": "Emsta",
      "bakkes_player_id": 479,
      "platform_id_string": "Switch|16524639776497221463|0",
      "team_num": 0,
      "score": 64,
      "goals": 0,
      "saves": 0,
      "assists": 0,
      "shots": 1,
      "mmr": 816.9940185546875,
      "is_primary_player": false,
      "is_in_game": false,
      "skill_rank": {
        "tier": 0,
        "division": 0,
        "matches_played": 9
      }
    },
    {
      "name": "shoneywaco",
      "bakkes_player_id": 480,
      "platform_id_string": "XboxOne|2535413724860102|0",
      "team_num": 1,
      "score": 881,
      "goals": 5,
      "saves": 1,
      "assists": 2,
      "shots": 7,
      "mmr": 789.4519653320312,
      "is_primary_player": false,
      "is_in_game": true,
      "skill_rank": {
        "tier": 12,
        "division": 1,
        "matches_played": 322
      }
    }
  ],
  "primary_player_starting_mmr": 783.2140502929688,
  "primary_player_ending_mmr": 791.7059936523438,
  "primary_bakkes_player_id": 478,
  "game_state": 2
}
```
</details>
## Docker Web Server and Stats Database Description

The Stat Web Server has two functions:

* Provide a REST api for the Plugin to send data
* Provide a Web Frontend for viewing in-game information and stats

The docker container contains the web server which will allow you to see your stats in real 
time, as well as provides an interface for the plugin to 'talk' to.  The plugin will send live 
in-game data to the web server which will be stored in a Mongo database.  You can use any tool 
you like to view the data, or use the built-in web-server to view the data.


### Installation

* Requirements: Docker / Docker Compose
* BakkesMod

1. Install the Stats Scraper Plugin from the BakkesMod plugin site (TODO: Link here)
2. Install Docker
3. Create external volume to store database named `rocket-league-db`
4. Run docker compose -- * Use example docker compose file in this repo (TODO: Link here)
5. Verify your web server is running by going to http://localhost:8822/  You should see the home 
   page.
6. Play a game of 'Ranked Duos' to verify that the scoreboard is updating in real time

## NOTES
* Right now, the only playlist that is supported is Ranked Duos, I'm working on more game modes
* Submit an issue to make a request for a feature here (TODO: Link to issues)
