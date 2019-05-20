# Introduction
 In this short tutorial we are going to play with building stylization (in a simple water flood demo).
You will be able to change buildings style (edges, roof, walls) using shaders.
 For a simpler tutorial to show buildings with just a few lines of code see  
 _http://www.itowns-project.org/itowns/docs/#tutorials/Display-a-geometry-layer_


![title image](https://github.com/itownsResearch/docs/blob/master/stylizationImageTitle.jpg?raw=true)
### live demo: https://itownsresearch.github.io/itowns/examples/stylization.html


# Work on your computer
This demo is using itowns.js from itownsresearch (https://github.com/itownsResearch/itowns)
You will find the build in dist/
- The simplest use for you is to copy the repository and it will work directly on your computer (using a local server)! 
- The other way to work for this tutorial is to use npm as a server and also rebuild the source (not really needed!)


# Let's start!
## Get the source
The sources are here: https://github.com/itownsResearch/itowns
- You can download the zip or clone the repo (git clone https://github.com/itownsResearch/itowns)

## Launch the demo
- For webpages to work fine locally you will need a webserver. You can use appache, python, node... Then the demo will be accessible at **localhost:[yourport]/examples/stylization.html**
(You can see all examples at localhost:[yourport]/examples)
- Note, if you have npm, you can install a very light http server using command `npm install -g http-server` and then launch it just with the command `http-server` and you are ready to go.
- Another technic that offer the possibility to modify itowns core:
   - install npm (it comes with nodejs https://nodejs.org/en/)
   - after cloning/copying the itownsresearch/itowns sources, in itowns directory:
    
     `npm install`

     `npm start`

# Let's understand the code and play with it
