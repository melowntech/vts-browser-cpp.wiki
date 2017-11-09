# Navigation

## Pan, Rotate and Zoom

These methos of class `Map` are designed for incremental changes made by user.
You pass in directly the differences in mouse position since last frame.
These functions also work with inertia, making all the movements smooth and nice.

## Position Point, Rotation, View Extent and Fov

These setters and getters directly change the target position of the map.
The mode in which they are applied is determined by the `NavigationType` argument.

- Instant - will immediately apply the change, without any inertia or delay.
- Quick - is for regular navigation, the camera moves the faster the further it is from the desired value.
- FlyOver - is designed for flies over long distances with perceptually invariant speed of changes on the screen.

The _point_ is the actual position given in navigation coordinates.
The _rotation_ is pitch, yaw and roll in degrees.
The _view extent_ is physical length that should all be visible in the camera, at the distance of the center of orbit.
And the _fov_ (field of view) is angle in degrees, at which the camera sees the view extent.

The distance between camera center and center of orbit is computed directly from the fov and view extent.

## Other Methods

Method `Map::resetPositionAltitude` will move the current position vertically to sit directly on the terrain.

Method `Map::resetPositionRotation` will realign the camera to look straight down onto the map with top pointing towards north.

Methods `Map::setPositionJson` and `Map::getPositionJson` set or retrieve current position as a single json-encoded string.
This is the format that is used in the map config itself.

Methods `Map::setPositionUrl` and `Map::getPositionUrl` set or retrieve current position as a single url-encoded string.
This is the format that the [VTS Browser JS](https://github.com/Melown/vts-browser-js) shows in the URL parameter.

## Navigation Modes

These two are the basic navigation modes.

- Free - the camera is allowed to move freely without any restrictions.
  It considers the planet as a uniform sphere without any notions of poles.
- Azimuthal - this considers the planet as an actual map and limits the camera to movements in which people should maintain their sense of orientation.

However, as the azimuthal mode implies limitations, that are unnecessary in close zoom levels, and as the free mode allows people to lose context, the best option is to somehow switch between these two.

- Dynamic - the navigation starts as if in azimuthal mode and switches to free mode when the camera gets too close to a pole, or when the camera yaw is changed.
- Seamless - allows to switch between the two basic modes back and forth based on the zoom level.





