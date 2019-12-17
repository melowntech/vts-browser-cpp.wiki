# VTS Browser WASM

![vts-browser-wasm.png](vts-browser-wasm.png)

This is an application to show and test the web assembly (wasm) port of VTS browser.

The c++ code is compiled with [Emscripten](https://emscripten.org) into the wasm, which is run in the browser.
It requires shared memory buffers, which is bleeding edge technology only recently added to the wasm,
therefore the whole VTS wasm port should be considered highly experimental.

The application is designed to closely mimic the behavior of the desktop application.
It provides toggles for some of the basic configuration options, timing measurements, statistics and search capabilities.
All of the GUI is done completely with usual html/css/js.

It uses regular html5 canvas to provide WebGL2 context to the application.
Rendering is done with the vts-renderer library, same as with the desktop application.
However, there are few small differences due to some limitations in WebGL2 compared to OpenGL / OpenGL ES.
Most notably, the MSAA (multi sample anti-aliasing) is not supported.

You can [try the applications](https://melowntech.github.io/vts-wasm-example) yourself.


