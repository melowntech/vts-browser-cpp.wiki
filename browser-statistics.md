
# Statistics

The statistical data are accessed as `Map::statistics`.
For common users of the map, these has only a little use.
However, they may be a valuable source of information during application development.

Some interesting fields:
- `MapStatistics::meshesRenderedTotal` - this is total number of nodes that has been rendered in last frame. The actual number of draw calls may be higher.
- `MapStatistics::resourcesDownloaded` - total number, since last `MapStatistics::resetAll`, of files downloaded.
- `MapStatistics::currentGpuMemUse` and `MapStatistics::currentRamMemUse` - an __estimation__ of memory currently in use by resources.

