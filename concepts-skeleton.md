# Skeleton

We highly recommend to take a look at the [minimal application example](examples-minimal).

## Map

Map class is the foundation of the whole application.
It keeps track of current map config, maintains all resources, decides on what to download, what to render and so on.

## Camera

Camera defines where on the planet is the viewer, in which direction is it looking and several other properties.
It also provides the application (or the rendering library) with lists of meshes that should be rendered.

## Navigation

Navigation provides panning, zooming and rotation operations to the camera, all based on simple inputs such as relative mouse movement.
It is also capable of smooth and perceptually invariant fly overs to potentially distant points.

## Initialization

To create the Map, you have to pass `MapCreateOptions` structure, which contains immutable configuration for the map, such as client-id or disk cache options.
You also pass a content fetcher instance. You may create default one with `Fetcher::create(FetcherOptions())`. See [fetcher](browser-fetcher) for more details.

The map is then initialized by calling `Map::dataInitialize` and `Map::renderInitialize`.

Next, you need to configure [callbacks](browser-callbacks) through which the Map tells the application to load resources.

Lastly a call to `Map::setMapConfigPath` configures an url to a map config and, optionally, an url to authentication token.

## Main Loop

In the main loop, the map is kept updated by calling `Map::dataTick` and `Map::renderTick`.

The `Map::dataTick` will, in turn, call the `load*` callbacks, which are used to pass necessary resources to the application.

The `Map::renderTick` accounts for all the changes and elapsed time.
It updates all linked navigations and cameras.
It decides what each camera should render.
It decides what new resources needs to be downloaded.
It clears some no longer needed resources. Etc.

Contrary to the name, the render function does not actually render anything.
Instead, it only regenerates information needed for the application to do the [rendering](concepts-rendering) itself.

## Finalization

Finally, before the map can be destroyed, it is deinitialized by a call to `Map::dataFinalize` and `Map::renderFinalize`.

***

Note: All of the _initialization_, _tick_ and _finalization_ methods are in pairs to allow for use of a [secondary thread](concepts-threads) to maintain the data in a lag-free manner.

Note: The minimal application, for the sake of simplicity, uses the rendering library too.



