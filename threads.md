# Thread Model

To maximize the experience, the rendering process should be as fluent as possible. However, some operations, like disk accesses or resource decoding, may take quite long time. Therefore such operations should be moved to separate thread.

The library is designed to work basically with two threads. The original thread, in which the map was created, also called render thread, is used to render, navigate or change any configuration and should be fluent and responsive. The other thread, called data thread, is used for the time consuming tasks. It manages all resources, from downloading, through decoding to unloading.