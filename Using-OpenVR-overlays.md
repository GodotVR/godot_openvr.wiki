# Using OpenVR overlays

OpenVR has an overlay feature, which allows you to draw graphics onto planes located in the OpenVR world. These are drawn on top of other OpenVR applications that might be running, like games. Unlike normal OpenVR applications that can only run one at a time, overlay applications run alongside normal OpenVR applications.

These overlays can be attached to the HMD or the controllers (so it will track/move with them), or statically positioned in the OpenVR space.

Possible use cases for overlays are chat overlays for streamers, displaying advanced OpenVR settings, simple widgets like displaying time, FPS or desktop Windows in the VR world, and many more. Yes, even the built-in SteamVR dashboard is an overlay!

## Getting a version of Godot OpenVR with overlay support

The released asset library version does not have support for overlays just yet (this will come with the release of Godot 3.2), so you will need to use the Godot OpenVR master branch for now.

## Basic concepts

Overlays are implemented in Godot OpenVR as a GDNative script (it's basically like a GDScript you would attach to any node, but built using C++), that you just have to attach to any Viewport node. It then converts that Viewport node into an overlay automatically. This also means you can have more than one overlay!

## From empty to overlay - step by step

### Create a new Godot project

### Initialize Godot OpenVR

### Attach the OpenVROverlay to a Viewport

### Let's put some things to display on the overlay