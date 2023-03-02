# Rocket League BakkesMod Stat Scraper Plugin

In a hurry?  Check out the [[Quick Start]]!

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
