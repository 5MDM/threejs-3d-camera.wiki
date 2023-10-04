# Introduction
## About
@5mdm/threejs-3d-camera is a package I made to use in games. It's made for [threejs](https://threejs.org/docs/index.html#manual/en/introduction/Installation), which is a 3d javascript library for making 3d things. This package contains two classes: ControlCamera and MovementCamera.
There is a jsdoc file with the documentation of all the properties of the class, but I currently can't get Github pages to work (Oct 3). So you'll need to download [these files](https://github.com/5MDM/threejs-3d-camera/tree/main/out) and view it using something like [Vitejs](https://vitejs.dev/). Feel free to make changes to this repo

## Getting Started
Before you use this, you should know how to code in Javascript and be able to use threejs. It shouldn't be too hard to learn threejs to make a game or just a scene

## The Exported Classes
### Control Camera
ControlCamera is a class that makes a camera that you can look around in first person point of view. You're able to look around, but you aren't able to move. The class calls its onPointerMove function, which is defined by the user, whenever someone swipes to rotate the camera. With this, you're able to add sensitivity by yourself and a lot of other things

### MovementCamera
MovementCamera, which extends ControlCamera, adds movement capability to ControlCamera. This allows you to move and look around like an actual player. However, MovementCamera does not have collision detection. To add collision detection, you can make a class that extends MovementCamera that overrides the movement functions to detect collision before moving