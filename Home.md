# Rocket League BakkesMod Stat Scraper Plugin

## Overview

Run your own 'tracker' for Rocket League!  Track all your stats and display them on your own website.

This project contains two separate components:

1. A plugin for [BakkesMod](https://github.com/bakkesmodorg) using the BakkesModSDK [Installation Instructions](#)
2. A Web Server - [A docker container](https://hub.docker.com/repository/docker/johnofcamas/stat-scraper-web/general) 
 that runs a web server for viewing stats and mongo database for storing stats. [Installation Instructions](#)

## BakkesMod Plugin "Game / Stat Tracker"

This plugin will capture game data for 2v2 (more to come later) and send the data to your own database for long term tracking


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
