# Options

Options are accessed through method `Map::options`. It allows to control some aspects of the map at runtime.
You may change them anywhere in the render thread.
Most changes will take effect immediately, others will propagate slowly as the map is regenerated.
You may enforce the whole map to regenerate by calling `Map::purgeViewCache`.

Some interesting fields:
- `MapOptions::maxTexelToPixelScale` - specifies the maximum size, in pixels, to which a single texel (texture pixel) is allowed to be magnified. Higher values mean lower quality, but faster loading and less memory consumed.
- `MapOptions::viewExtentLimitScaleMin` and `MapOptions::viewExtentLimitScaleMax` - specifies the allowed range for zoom.
- `MapOptions::targetResourcesMemoryKB` - soft memory limit. The library will start releasing resources when it reaches this threshold. However, more memory may be in use if the library actually needs it to make a full render. The limit is only an approximation.
- `MapOptions::navigationMode` - _azimuthal_, _free_ - the map is locked to the specified mode, _dynamic_ - the map starts at _azimuthal_ and switches to _free_ when appropriate, _seamless_ - the map switches between _free_ and _azimuthal_ based on zoom.

Furthermore, `ControlOptions` may be acessed with `MapOptions::controlOptions`. It controls how the map reacts to navigation input.
- `ControlOptions::sensitivity*` - multiplication coefficient applied to the mouse inputs in methods `Map::pan`, `Map::rotate` and `Map::zoom` respectively.
- `ControlOptions::inertia*` - coefficient in range _[0 - 1)_. Value zero disables the inertia completely. Larger values make the effect last longer while doing smaller steps.
