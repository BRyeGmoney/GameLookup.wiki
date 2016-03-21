# Getting Started 
### v0.1 - NODE.JS only
First up, check the 

> config.json 

file in the backend folder. The node server interacts with the GiantBomb and GamesDB APIs. At the moment, only Giantbomb requires an api key for access, so go to 

> http://www.giantbomb.com/api/

to receive one and paste it into the key field for the giantbomb host.

Assuming you have node.js installed, navigate to the backend folder through your command line and

`node gamesearch`

will run the local node server.

# Using The Tool

Open
 
>index.html

in your browser of choice, typing in any game name into the search field will query both Giantbomb and GamesDB and populate the respective dropdowns with the results.

Selecting the right game that you were looking for in both dropdowns will yield a fully bbcode formatted post in line with UGC's current description formatting standard.

##v0.1 Description Populating
At the moment, each dropdown statically modifies its own fields.
ie. Giantbomb will populate info and screens. 
    GamesDB will populate plot and trailer.

The image gallery is not functional, the first two images are used in the screens field from the list of Giantbomb results.