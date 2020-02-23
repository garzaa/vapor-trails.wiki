# The Basics
Most of my sprites are an atlas of 2D images that I move around in the editor during animations, explained through this Twitter thread [here](https://twitter.com/sevencrane/status/1135745619786489857).

One caveat: I don't chop up the framerate in the animator anymore; instead I use the ToonMotion class in this project. Most animations have a framerate of 16-24 FPS and a sample rate of 32 so things don't get weird.