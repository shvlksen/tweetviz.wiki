# Welcome to the tweetviz wiki!

I'll be adding detailed instructions here, if needed. Right now just listing a problem I'm facing.

## Current state:

The app opens a Twitter Streaming API connection and listens to the twitter stream, capturing randomly.
If the tweet is geo tagged, it takes the lat-long values directly, or computes them from twitter's place guesses.
It stores the tweet and the location values in a database and periodically writes these to a json file.
On the client side, there is a D3 world map (mercator projection) and D3 reads the json file of the coordinates and using the same projection, overlays them on the map.

## Problem: 

The projected coordinate values are messed up due to Twitter's guessing inaccuracies and possibly D3 projection mismanagement issues from my side(?)

Some of the coordinates are marked properly on the map, but many of them are on the edge of the map (showing that their values are outside the bounding box of the world map projection here). Notice the half dots along the left edge of the map.

### Update: 

Trying out various mercator interpreter functions for the x,y coordinates and two cases are relatively nearly there. Still some fine tuning to be done, but its mostly working:


![Screenshot of the work in progress -1 ](https://raw.githubusercontent.com/shvlksen/tweetviz/master/public/images/d3-viz-mer1.png)

![Screenshot of the work in progress -2 ](https://raw.githubusercontent.com/shvlksen/tweetviz/master/public/images/d3-viz-mer2.png)
