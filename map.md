# Map

Map is the foundation class of the whole application. It keeps track of current map config, maintains all resources, decides on what to download, what to render and so on.

## Initialization

To create the Map, you have to pass `MapCreateOptions` structure, which contains immutable configuration for the map, such as client-id or disk cache options.

The map is then initialized by calling `dataInitialize`, which is used to pass a fetcher, and `renderInitialize`.
Default fetcher is obtained as `Fetcher::create(FetcherOptions())`, or you may use your own content [fetcher](fetcher).

_Note:_ All of the initialization, tick and finalization methods are in pairs to allow for use of a [secondary thread](threads) to maintain the data in a lag-free manner.

Next, you need to configure callbacks through which the Map tells the application to load [resources](resources).

Lastly a call to `setMapConfigPath` configures an url to a map config and, optionally, an url to authentication token.

## Main Loop

In the main loop, the map is kept updated by calling `dataTick` and `renderTick`.

The `dataTick` will, in turn, call the `load*` callbacks.
The `renderTick` will call other callbacks, if they are set.

Contrary to the name, the render function does not actually render anything. Instead, it only regenerates information needed for the application to do the [rendering](rendering) itself.

## Finalization

Finally, before the map can be destroyed, it is deinitialized by a call to `dataFinalize` and `renderFinalize`.

