# Map Callbacks

Callbacks are accessed as `Map::callbacks`.

Two callbacks are required: `MapCallbacks::loadTexture` and `MapCallbacks::loadMesh`.
See [rendering](concepts-rendering) for more information on their usage.

All other callbacks are optional.

The `MapCallbacks::mapconfigAvailable` is the first one to be called.
This is called immediately when the mapconfig is downloaded and succesfully parsed, but before any other resources are requested.
It is suitable place to change view or initial position.
Moreover, SRS conversions are avaialbe now.
It is called from inside `Map::renderTickPrepare`.

The `MapCallbacks::mapconfigReady` is called when all other parts of the map configuration (eg. virtual surface tileset mapping, bound layer snippets, etc.) are downloaded.
At this point, the map is fully initialized and may start rendering (although, more resources will be needed for a complete render).
It is called from inside `Map::renderTickPrepare`.

Callbacks `MapCallbacks::cameraOverride*` can be used to retrieve and/or modify the respective properties of camera.
This is useful for rendering the same map with multiple cameras or for stereoscopic projections.
They are called from inside `Map::renderTickRender`.

Callbacks `MapCallbacks::collidersOverride*` can be used to set properties for collider probes.
This is useful to retrieve meshes for collision purposes.
They are called from inside `Map::renderTickColliders`.


