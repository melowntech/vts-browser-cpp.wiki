# Camera

For some application, the default navigation may not be applicable and you may want to have exact control over the camera.

## Viewport size

It is used to determine which LODs should be rendered.
It is set in pixels.

## View

Can be set in two ways.

- As a triplet of eye position, target position and up vector.
  They are given in physical SRS.
  When some resources needs to be downloaded, their priority is computed by their distance to the target given here.

- As view matrix directly.
  Resource priorities are given by distance from the camera origin.

## projection

Projection parameters may also be set in two ways.

- As a triplet of fov (in degrees), near plane and far plane distances (in physical units).

- As projection matrix directly.
  This allows eg. to create projections valid for individual eyes in stereoscopic rendering.

Method suggestedNearFar can be used to compute reasonably good near and far projection plane distances based on previously set view properties.
