### Step by step guide for getting up and going quickly with the plugin
1. Install [BakkesMod](https://www.bakkesmod.com/) (if you haven't already)
1. Install the Stats Scraper Plugin from the BakkesMod plugin site (TODO: Link here)
1. Install [Docker Desktop](https://www.docker.com)
1. Run the docker container:
   1. download the sample [docker-compose.yaml](https://github.com/johnsturgeon/stat-scraper/blob/master/web_docker/docker-compose.yaml) and save it somewhere on your computer
   1. Open a terminal (or PowerShell)
   1. Go to the folder that you downloaded the `docker-compose.yaml` file and type `docker compose up -d`
1. Test the installation by going to http://localhost:8822/ in a browser (you should see the home page)
1. Play a game of 'Ranked Duos' to verify that the scoreboard is updating in real time

### Additional notes
* Right now, the only playlist that is supported is Ranked Duos, I'm working on more game modes
* Submit an issue to make a request for a feature here (TODO: Link to issues)
