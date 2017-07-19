# Map

Map is the foundation class of the whole application. It keeps track of current map config, maintains all resources, decides on what to download, what to render and so on.

## Initialization

To create the Map, you have to pass `MapCreateOptions` structure, which contains immutable configuration for the map, such as client-id or disk cache options.

The map is then initialized by calling `Map::dataInitialize`, which is used to pass a fetcher, and `Map::renderInitialize`.
Default fetcher is obtained as `Fetcher::create(FetcherOptions())`, or you may use your own content [fetcher](fetcher).

Next, you need to configure callbacks through which the Map tells the application to load [resources](resources).

Lastly a call to `Map::setMapConfigPath` configures an url to a map config and, optionally, an url to authentication token.

```c++
using namespace vts;

void loadTexture(ResourceInfo &info, const GpuTextureSpec &spec);
void loadMesh(ResourceInfo &info, const GpuMeshSpec &spec);

MapCreateOptions optionsMap;
optionsMap.clientId = "your client id";
Map map(optionsMap);

FetcherOptions optionsFetcher;
std::shared_ptr<Fetcher> fetcher = Fetcher::create(optionsFetcher);
map.dataInitialize(fetcher)

map.callbacks().loadTexture = std::bind(&loadTexture, std::placeholders::_1, std::placeholders::_2);
map.callbacks().loadMesh = std::bind(&loadMesh, std::placeholders::_1, std::placeholders::_2);
map.renderInitialize();

map.setMapConfigPath("your map config url", "your authentication token url");
```

## Main Loop

In the main loop, the map is kept updated by calling `Map::dataTick`, `Map::renderTickPrepare` and `Map::renderTickRender`.

The `Map::dataTick` will, in turn, call the `load*` callbacks. It also initiates downloads of new resources and handles whatever has finished downloading. It will often access hard drive to use it as a cache for the resources, therefore it may block for a significant time.

The `Map::renderTickPrepare` does some maintenance tasks. It updates camera based on the `Map::pan` calls and other changes to navigation. It also determines what needs to be downloaded or released. It is meant to be called once on the beginning of each frame.

The `Map::renderTickRender` calls callbacks to retrieve the actual camera for render. Then, it determines what to render. Contrary to the name, the render function does not actually render anything. Instead, it only regenerates information needed for the application to do the [rendering](rendering) itself. This function may be called multiple times per frame, to allow for multi-view rendering and/or stereoscopic projections.

```c++
while (!shouldApplicationClose)
{
  // process event loop, mouse callbacks should call pan and/or rotate
  map.dataTick();
  map.renderTickPrepare();
  map.renderTickRender(windowWidth, windowHeight);
  // actually render all from map.draws()
}
```

## Finalization

Finally, before the map can be destroyed, it is deinitialized by a call to `Map::dataFinalize` and `Map::renderFinalize`.

```c++
map.renderFinalize();
map.dataFinalize();
```

***
Note: All of the _initialization_, _tick_ and _finalization_ methods are in pairs to allow for use of a [secondary thread](threads) to maintain the data in a lag-free manner.