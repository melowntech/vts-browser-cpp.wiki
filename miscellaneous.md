# Miscellaneous

## Options

Options are accessed through method `Map::options`. It allows to control some aspects of the map at runtime. You may change them anywhere in the render thread. Most changes will take effect immediately, others will propagate slowly as the map is regenerated. You may enforce the whole map to regenerate by calling `Map::purgeTraverseCache`.

Some interesting fields:
- `MapOptions::maxTexelToPixelScale` - specifies the maximum size, in pixels, to which a single texel (texture pixel) is allowed to be magnified. Higher values mean lower quality, but faster loading and less memory consumed.
- `MapOptions::positionViewExtentMin` and `MapOptions::positionViewExtentMax` - specifies the allowed range for zoom.
- `MapOptions::cameraSensitivity*` - multiplication coefficient applied to the mouse inputs in methods `Map::pan`, `Map::rotate` and `Map::zoom` respectively.
- `MapOptions::cameraInertia*` - coefficient in range _[0 - 1)_. Value zero disables the inertia completely. Larger values make the effect last longer while doing smaller steps.
- `MapOptions::navigationLatitudeThreshold` - latitude threshold, at which the navigation is allowed to change from azimuthal to free.
- `MapOptions::maxResourcesMemory` - soft limit, at which the memory is kept.
- `MapOptions::navigationMode` - _azimuthal_, _free_ - the map is locked to the specified mode, _dynamic_ - the map starts at _azimuthal_ and switches to _free_ when appropriate.
- `MapOptions::searchResultsFilter` - allow the library to filter, reorder and relabel the search results.

Additionally, functions `setLogMask`, `setLogConsole` and `setLogFile` allow the application to control how the library should log. These functions behave the same as for other vts components.

## Map Callbacks

Callbacks are accessed as `Map::options`. Two callbacks are required: `MapCallbacks::loadTexture` and `MapCallbacks::loadMesh`. The other callbacks are optional.

Callbacks `MapCallbacks::cameraOverride*` can be used to retrieve and/or modify the respective properties of camera. This can be used to gain more precise control over it. Eg. for stereographic projections or navigation with rotation represented by quaternions (to avoid gimbal locks).

## Statistics

The statistical data are accessed as `Map::statistics`. For common users of the map, these has only a little use. However, they are valuable source of information during the development of the library.

Some interesting fields:
- `MapStatistics::meshesRenderedTotal` - this is total number of nodes that has been rendered in last frame. The actual number of draw calls may be higher.
- `MapStatistics::resourcesDownloaded` - total number, since last `MapStatistics::resetAll`, of files downloaded.
- `MapStatistics::currentGpuMemUse` and `MapStatistics::currentRamMemUse` - an __estimation__ of memory currently in use by resources.

