# Rendering

The browser library is completely rendering api agnostic.
You may use it with DirectX, Vulkan, Metal, OpenGL or anything else.
However, it is designed to be used mostly with OpenGL and some mapping or data reorganization might be needed otherwise.

Yet the rendering is integral part of the VTS browser and, therefore, a second library is provided, which does all the actual rendering using OpenGL or OpenGL ES.

Using the rendering library makes it a lot simpler to start the development of an application on top of VTS Browser CPP.

The rendering library requires OpenGL version 3.3 or OpenGL ES 3.0.

## Rendering with the Renderer Library

This is as simple as:

1. Create instance of `renderer::Renderer`.
1. Call `renderer::loadGlFunctions` and pass it a function that retrieves OpenGL function pointers. This is only necessary once.
1. Set resource load callbacks.
1. Call `Renderer::initialize`, which loads shaders and other data.
1. Call `Renderer::render` every frame.
   Pass the `Camera` pointer to this function.
1. Call `Renderer::finalize` to unload all the shaders and other data.

All calls into this library expect a valid OpenGL context has already been created and is bound to the current thread.
However, the context creation is still left to to the application.

See [vts-browser-minimal](examples-minimal) on how the library is used.

## Rendering without the Renderer Library

Structure `DrawTask` has the required data for a single draw.
The field `DrawTask::mesh` is always valid and is the value set in the field `ResourceInfo::userData`, which should uniquely identify the mesh previously loaded.
Field `DrawTask::texColor`, if valid, is identifier for a color texture previously loaded.
It should modulate the color of the whole draw.
The `DrawTask::color` is an uniform color to modulate the whole draw too.
Field `DrawTask::texMask`, if valid, is used to mask out invalid parts of the mesh.
Field `DrawTask::externalUv`, if true, signals the application to use second set of uv coordinates.
Field `DrawTask::mv` is 4x4 model-view transformation matrix.
Field `DrawTask::uvm` is 3x3 matrix for uv coordinates transformation.
The `DrawTask::uvClip` contains left, bottom, right and top margins, in external uv coordinate system, that should be discarded in the rendering.

Structure `CameraDraws` contains collections of `DrawTask`s separated into several categories.
The application should first render all `CameraDraws::opaque` tasks, then all `CameraDraws::transparent`, then `CameraDraws::geodata` and optionally also `CameraDraws::infographics`.
The _opaque_ tasks may be rendered in any order the application sees fit, but the _transparent_ tasks are expected to be rendered in the specified order.
Moreover, the application is, of course, free to render anything in between these categories.

The `CameraDraws::camera` also contains all relevant information about the camera used for the rendering.

### Resources

The library needs to work with two types of resources: textures and meshes.

The Map takes care of decoding them from any transfer format, however, it needs to pass it to the application for it to render them.
The application configures callbacks for that reason.

#### load* callbacks

A function to load a texture or mesh must take a reference to `ResourceInfo` and `GpuTextureSpec` or `GpuMeshSpec` respectively.
The function is obliged to set member `ResourceInfo.userData`, which is later used by the map to reference the specific texture or mesh in rendering.
It should also set all the other members of the `ResourceInfo`, namely `ramMemoryCost` and `gpuMemoryCost` to indicate memory usage by that specific resource.

Note: the `ResourceInfo.userData` is of type `std::shared_ptr<void>`.
You may, however, use it with any class you wish.
For example: `resourceInfo.userData = std::make_shared<MyTextureClass>();`.
Despite the pointer being cast to void, the shared_ptr *will call the appropriate destructor* eventually.

#### Texture

The structure `GpuTextureSpec` contains all the required information for the application to load the texture to gpu.
Fields `width` and `height` is the resolution of the texture, in pixels.
Attribute `components` specifies number of color channels per pixel.
Attribute `type` defines type for each pixel and is, naturally, same for all channels.
The field `buffer` (of type [Buffer](browser-buffer)) contains the raw data.
Finally, the attributes `filterMode` and `wrapMode` define how the texture should be configured.

#### Mesh

The structure `GpuMeshSpec` is slightly more complex.

The mesh is composed of multiple graphics primitives (usually triangles).
The primitives are defined by its vertices.
However, multiple primitives may share some of its vertices, therefore, it is common to separate all unique vertices into its own array and reference them by indices.

Each vertex may contain several data, eg. position, uv coordinates or normal coordinates, called attributes.
These attributes are of different types and different dimensionality.
Luckily, the attributes configuration is always the same for all vertices in a single mesh.

The type of primitives in this mesh is given by the field `faceMode`.
All the attributes configuration is in vector field `attributes`, each with fields `type`, `components` (dimensionality), `stride` and `offset`.
The `stride` specifies the number of bytes from the beginning of one vertex to the beginning of consecutive one and the `offset` is number of bytes of the first byte of the first vertex from the beginning of the vertices buffer.
Finally, the actual data are in [buffers](browser-buffer) `vertices` and `indices`. The count of vertices and indices is given by `verticesCount` and `indicesCount` respectively.
Each vertex index is 16 bit unsigned int.

## Combined Approach

You may also choose a combination of both approaches.
This, however, assumes that you want to use OpenGL.

You may use the renderer library to manage the resources for you (and use the corresponding classes), while doing your own rendering.
Just set the map callbacks to the functions from the rendering library, but do not call the `renderer::render` function.





