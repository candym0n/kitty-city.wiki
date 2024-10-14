# What are scenes in Kitty City?
Scenes are the different parts of the game. Right now, there are only two scenes:
1. Loading Screen
2. Actual game
Scenes are really not a big topic whatsoever so this page is kinda small.
Scenes have three important methods:
1. Load (called when it is switched to this scene, setup stuff)
2. Init (called by load, just a way to organize code)
3. Update (called every frame, used for updating and drawing)

# Loading Screen
The loading screen is responsible for making sure that everything is loaded properly, like images and background images. It also makes sure that the user clicks the screen so that music can play.

Here is a basic implementation in psudeo-code:
```
method Load {
  load everything
  when everything is loaded call Init
}

method Init {
  Alert that everything has loaded
}

method Update {
  If things are not loaded {
    Draw the little spinning santa kitties
  } else {
    Draw the starting screen
  }

  If the start button is clicked {
    switch to the main game
  }
}
```
This Load function is the first thing that is called when you go to the Kitty City game.

# Main game
Arguably the most important file of the entire project... The Main Game! It is responsible for "gluing" the entire project together. My goal is to make this one of the smallest files, as it should be composed mostly of calling other functions within the Update function, and setting up event listeners.

Here it is in pseudo-code:
```
method Load {
  Setup all of the event listeners
  Call Init
}

method Init {
  Currently does nothing
}

method Update {
  Update cats
  Draw everything
  Update the camera
}
```