# Options

All configuration options are accessible as a class in c++.
However, they can all be parsed from or converted to json for easier interfacing in c and other languages.

All the options are well commented in the source code.
To avoid replicating it, the documentation here are just links to the corresponding source files.

## Map

Configuration for the map is split into two parts:
- `MapCreateOptions` - can only be set before the map is created and cannot be modified afterwards.
- `MapRuntimeOptions` - can be modified at any time.

[Source](https://github.com/melowntech/vts-browser-cpp/blob/master/browser/src/vts-libbrowser/include/vts-browser/mapOptions.hpp)

## Camera

All camera options can be changed at any time.

[Source](https://github.com/melowntech/vts-browser-cpp/blob/master/browser/src/vts-libbrowser/include/vts-browser/cameraOptions.hpp)

## Navigation

All navigation options can be changed at any time.

[Source](https://github.com/melowntech/vts-browser-cpp/blob/master/browser/src/vts-libbrowser/include/vts-browser/navigationOptions.hpp)


***

Note: All options should be modified from the main/rendering thread only.





