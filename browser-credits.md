# Credits

Credits is a list of people or organizations who prepare the raw mapping data.

Structure `MapCredits`, accessed as `Map::credits()`, stores all credits relevant to the actual map.

Method `MapCredits::textFull` will generate a string with complete attributions in a recommended format.
If that is too long, one may use `MapCredits::textShort`, which produces a shortened version.

Alternatively, you may format the attributions in any way you want, based on the structured data provided.
The attributions are split into multiple scopes.
Currently `MapCredits::imagery` (meshes and textures) and `MapCredits::data` (country borders, street names, etc.).
Each of the scopes contains a vector of `MapCredits::Credit` structures, which contains `notice` (name of the contributor), `url` (if any), `hits` (number of uses of that particular attribution in the current map) and `maxLod` (maximum lod, where this attribution was used).

The credits are updated in the call to `Map::renderTickPrepare` (with one frame delay).



