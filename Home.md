# vts-browser-cpp Documentation

## vts Documentation

Documentation for the whole vts can be found at [read the docs](https://melown.readthedocs.io/).  It focuses on general explanation of the technology like map configurations, reference frames, surfaces, bound layers etc.  This wiki, on the other hand, focuses solely on the browser library documentation.

## Library Concepts and Guidelines

### Basic
- [Map](map) - core class that represents the map
- [Resources](resources) - textures and meshes
- [Rendering](rendering) - basic render & input loop
- [Navigation](navigation) - navigation related functionality

### Advanced
- [Credits](credits) - credits where credits due
- [Search](search) - search on the map
- [Fetcher](fetcher) - custom content fetcher
- [View](view) - changing view in the current map
- [Thread model](threads) - multithreaded applications
- [Miscellaneous](miscellaneous) - options, statistics, etc.
- [Buffer](buffer) - managed memory buffer
- [Math](math) - convenient math functions for use with eigen

## Example Applications

- Qt Application - minimalistic application that shows the basic usage of the library.
- GLFW Application - fairly complete application which shows (almost) all features available in the library.
