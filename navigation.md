# Navigation

## Pan

Method `Map::pan` is used to move around the map.
It is designed to directly take _x_ and _y_ coordinate changes (relative to previous frame) from mouse move callbacks. It will automatically make the movement relative to current camera orientation and compensate for inertia.

## Rotate

Method `Map::rotate` is used to change camera orientation on the map.
It should be called directly from the input callbacks and takes relative changes of the cursor as well.
The rotation is also made relative to current orientation and also takes inertia into account.

## Zoom

Method `Map::zoom` should be directly called from mouse wheel events.
It takes as a parameter a signed number of wheel _ticks_. Most mouses nowadays emit 120 _ticks_ when rotated a single _step_.
The zoom effect will account for inertia.

## Position Point

Methods `Map::setPositionPoint` and `Map::getPositionPoint` are used to set or query current center of orbit for objective position or camera origin for subjective position.
The position values are in relation to navigation srs.
These functions does not consider inertia.

## Position Rotation

Methods `Map::setPositionRotation` and `Map::getPositionRotation` set or query current camera orientation.
The orientation is represented as three euler angles _yaw_, _pitch_ and _roll_ in this order, measured in degrees.
It does not consider any inertia.

## View Extent

Methods `Map::setPositionViewExtent` and `Map::getPositionViewExtent` set or query the view extent, which is length on the map, in physical units, which will be fitted to the vertical view of the camera, assuming the camera is looking straight down to the terrain.

## Position Fov

Methods `Map::setPositionFov` and `Map::getPositionFov` are used to set or query current fov (field of view), which is angle, in degrees, at which the view extent is viewed.

## Position Json

Methods `Map::setPositionJson` and `Map::getPositionJson` set or retrieve current position as a single json-encoded string.

## Other Methods

Method `Map::resetPositionAltitude` will move the current position vertically to sit directly on the terrain.

Method `Map::resetPositionRotation` will realign the camera to look straight down on the terrain with top pointing towards north.

