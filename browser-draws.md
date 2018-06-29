# Draws

Class `MapDraws`, accessed as `Map::draws`, contains all current draw tasks.

The draws are regenerated in every call to `Map::renderTickRender`.

Fields `opaque`, `transparent`, `geodata` and `infographics` ara arays of the individual tasks for the particular category.

The opaque tasks are ordered front-to-back to reduce pixel overdraws, but you may draw them in any order you want.

The transparent tasks should be rendered in the exact order in which they have been provided, otherwise you may see some flickering.

The infographics are optional and usualy serve for debugging purposes only.

Moreover, the field `camera` contains information about the camera properties (matrices) that were used to generate it.
