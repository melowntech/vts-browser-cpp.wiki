# VTS Browser CPP Documentation

## VTS Documentation

Documentation for the whole VTS can be found at [read the docs](https://melown.readthedocs.io/).
It focuses on general explanation of the technology like map configurations, reference frames, surfaces, bound layers etc.
It also contains complete documentation for server components.

This wiki, on the other hand, focuses solely on the c++ browser libraries.

## Repository Contents

This repository contains two libraries:

- [libvts-browser](browser-browser) - the core library that implements VTS browser
- [libvts-renderer](renderer-renderer) - OpenGL and OpenGL ES based rendering library

Moreover, there are several example applications:

- [vts-browser-desktop](examples-desktop) - comprehensive application build for desktops
- [vts-browser-minimal](examples-minimal) - skeleton for a simple application in C or C++
- [vts-browser-ios](examples-ios) - simple application with touch controls
- the repository contains several more examples that are not covered here
  - minimal QT application
  - minimal C# application
  - example UWP application
  - web assembly application with SDL
  - web assembly application with html5 canvas directly

Example dependency graph:

![vts-browser-architecture.png](vts-browser-architecture.png)

## Library Concepts

The libraries usage is explained in [Concepts](concepts-concepts), in a tutorial like way.
It is designed to start with simple tasks and progress towards more advanced topics.

## API Reference

Reference manual for both libraries: [browser](browser-browser) and [renderer](renderer-renderer).

Anyway, the most up-to-date, complete and accurate API documentation are comments directly in the header files.

## Other Related Repositories

- [Build Wrapper](https://github.com/Melown/vts-browser-cpp-build-wrapper) - a wrapper that embeds build scripts for all 3rd-party dependencies
- [Unity 3D Plugin](https://github.com/Melown/vts-browser-unity-plugin) - VTS browser integration plugin for Unity 3D game engine


