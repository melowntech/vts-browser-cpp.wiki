# VTS Browser CPP Documentation

## VTS Documentation

Documentation for the whole VTS can be found at [read the docs](https://melown.readthedocs.io/).
It focuses on general explanation of the technology like map configurations, reference frames, surfaces, bound layers etc.

This wiki, on the other hand, focuses solely on the browser library documentation.

## Repository Contents

This repository contains two libraries:

- [vts-browser](browser-browser) - the core library that implements VTS client
- [vts-renderer](renderer-renderer) - OpenGL/ES based rendering library

Moreover, there are several example applications:

- [vts-browser-desktop](examples-desktop) - comprehensive application build for linux desktop
- [vts-browser-ios](examples-ios) - simple application with touch controls
- [vts-browser-minimal](examples-minimal) - minimal skeleton for a VTS enabled application

Dependency graph:

![vts-browser-architecture.png](vts-browser-architecture.png)

## Library Concepts

The library usage is explained in [Concepts](concepts-concepts).
It explains, in a tutorial like way, the basics of the API.
It is designed to start with simple tasks and progress towards more advanced topics.

## API Reference

Lastly, there is reference manual for both libraries: [browser](browser-browser) and [renderer](renderer-renderer).




