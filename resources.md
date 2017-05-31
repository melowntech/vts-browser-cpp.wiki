# Resources

The library needs to work with two types of resources: textures and meshes.

The Map takes care of decoding them from any necessary format, however, it needs to pass it to the application for it to render them. The application configures callbacks for that reason.

## load* callbacks

A function to load a texture or mesh must take a reference to `ResourceInfo` and `GpuTextureSpec` or `GpuMeshSpec` respectively. The function is obliged to set member `ResourceInfo.userData` which is later used by the map to reference the specific texture or mesh in rendering. It should also set the other members of the `ResourceInfo`, namely `ramMemoryCost` and `gpuMemoryCost` to indicate memory usage by that specific resource.

## Texture

The structure `GpuTextureSpec` contains all the required information for the application to load the texture to gpu.
Fields `width` and `height` is the resolution of the texture, in pixels.
Attribute `components` specifies number of bytes (color channels) per pixel.
Finally, the field `buffer` (of type [Buffer](buffer)) contains the raw data.

## Mesh

The structure `GpuMeshSpec` is slightly more complex.
The mesh is composed of multiple graphics primitives (usually triangles).
The primitives are defined by its vertices.
However, multiple primitives may share some of its vertices, therefore, it is common to separate all unique vertices into its own array and reference them by indices.
Each vertex may contain several data, eg. position, uv coordinates or normal coordinates, called attributes.
These attributes are of different types and different dimensionality.
Luckily, the attributes configuration is always the same for all vertices in a single mesh.

The type of primitives in this mesh is given by the field `faceMode`.
All the attributes configuration is in vector field `attributes`, each with fields `type`, `components` (dimensionality), `stride` and `offset`. The stride specifies number of bytes from the beginning of one vertex to the beginning of consecutive one and the offset is number of bytes of the first byte of the first vertex from the beginning of the vertices buffer.
Finally, the actual data are in [buffers](buffer) `vertices` and `indices`. The count of vertices and indices is given by `verticesCount` and `indicesCount` respectively.
Each vertex index is 32 bit unsigned int.
