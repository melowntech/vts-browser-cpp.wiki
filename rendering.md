# Rendering

The call to `renderTick` only prepares the data, but does not actually render them.
That is left to the application.

Structure `DrawTask` has the required data for a single draw.

The field `mesh` is always valid and is the value set in the field `userData` of structure `ResourceInfo`, which should uniquely identify the mesh previously loaded.

Field `texColor`, if valid, is identifier for a color texture. If it is not valid, field `color` should be used as a uniform flat color for the whole mesh instead.

Field `texMask`, if, valid, is used to mask out transparent parts of the mesh.

Field `externalUv`, if true, signals the application to use second set of uv coordinates.

Field `transparent`, if false, signals the application that there are no semitransparent pixels, which may be used for some optimizations.

Field `mvp` is 4*4 MVP matrix for position transformations.

Field `uvm` is 3*3 matrix for uv coordinates transformations.

