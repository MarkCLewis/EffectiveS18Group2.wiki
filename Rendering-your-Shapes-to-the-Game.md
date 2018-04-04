_(written by Kayla Hood - please contact me if you have any questions)_
# You can Render Stuff
You want to render some simple shapes but you don't know where I put that dang rendering engine? No worries, I've provided a simple example that can get you up and running in no time.

The rendering engine is located in "engine.Engine" but don't touch that. It's icky in there.
Instead, look at "_**engine.Game**_".

The main method in engine.Game shows an example for how to render your own shapes to the game. This example places a single rectangular prism in the world using the shapes.RectangularPrism class that I have defined. You can use any of the the shape classes in the "shapes" package in the same way that I've used the shapes.RectangularPrism class to render it in the game.

# What it should look like
[Google drive image](https://drive.google.com/file/d/1Uu2GRDtLKgG9ldEnyoPAtTFuun87iIfK/view?usp=sharing)

# Summary
- Make an instance of engine.Game
- Call "addShape" on your game instance once for each shape you want rendered
- Call "start()" on your game instance and it will open a window and render the scene

## Tips and Tricks
- To debug the game, you'll need to make the game window lose focus (so that you can use your mouse). Press the "alt" key and the "tab" key simultaneously to switch away from the game window.
- You can move around in the game world by using the "w", "a", "s", and "d" keys.

