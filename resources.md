# Resources

The library needs to work with two types of resources: textures and meshes.

The Map takes care of decoding them from any necessary format, however, it needs to pass it to the application for it to render them. The application configures callbacks for that reason.

## load* callbacks

A function to load a texture or mesh must take a reference to `ResourceInfo` and `GpuTextureSpec` or `GpuMeshSpec` respectively. The function is obliged to set member `ResourceInfo.userData` which is later used by the map to reference the specific texture or mesh in rendering. It should also set the other members of the `ResourceInfo`, namely `ramMemoryCost` and `gpuMemoryCost` to indicate memory usage by that specific resource.

Note: the `ResourceInfo.userData` is of type `std::shared_ptr<void>`, however it is safe to let it own your data. It *will call the appropriate destructor*. See [http://en.cppreference.com/w/cpp/memory/shared_ptr](http://en.cppreference.com/w/cpp/memory/shared_ptr) for more information.
Example callback function which loads texture:
```c++
void loadTexture(ResourceInfo &info, const GpuTextureSpec &spec)
{
    auto r = std::make_shared<GpuTextureImpl>();
    r->loadTexture(info, spec);
    info.userData = r;
}
```

## Texture

The structure `GpuTextureSpec` contains all the required information for the application to load the texture to gpu.
Fields `width` and `height` is the resolution of the texture, in pixels.
Attribute `components` specifies number of bytes (color channels) per pixel.
Finally, the field `buffer` (of type [Buffer](buffer)) contains the raw data.

Example loading texture using OpenGL:
```c++
GLenum findInternalFormat(const GpuTextureSpec &spec)
{
    switch (spec.components)
    {
    case 1: return GL_R8;
    case 2: return GL_RG8;
    case 3: return GL_RGB8;
    case 4: return GL_RGBA8;
    }
}

GLenum findFormat(const GpuTextureSpec &spec)
{
    switch (spec.components)
    {
    case 1: return GL_RED;
    case 2: return GL_RG;
    case 3: return GL_RGB;
    case 4: return GL_RGBA;
    }
}

void loadTexture(ResourceInfo &info, const GpuTextureSpec &spec)
{
    GLuint id;
    glGenTextures(1, &id);
    glBindTexture(GL_TEXTURE_2D, id);
    glTexImage2D(GL_TEXTURE_2D, 0, findInternalFormat(spec), spec.width, spec.height, 0, findFormat(spec), GL_UNSIGNED_BYTE, spec.buffer.data());
    glGenerateMipmap(GL_TEXTURE_2D);
    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_LINEAR_MIPMAP_LINEAR);
    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_LINEAR);
    info.gpuMemoryCost += spec.buffer.size();
    info.userData = ...
}
```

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

Example loading mesh using OpenGL:
```c++
void loadMesh(ResourceInfo &info, const GpuMeshSpec &spec)
{
    GLuint vao = 0, vbo = 0, vio = 0;
    glGenVertexArrays(1, &vao);
    glBindVertexArray(vao);
    glGenBuffers(1, &vbo);
    glBindBuffer(GL_ARRAY_BUFFER, vbo);
    glBufferData(GL_ARRAY_BUFFER, spec.vertices.size(), spec.vertices.data(), GL_STATIC_DRAW);
    if (spec.indicesCount)
    {
        glGenBuffers(1, &vio);
        glBindBuffer(GL_ELEMENT_ARRAY_BUFFER, vio);
        glBufferData(GL_ELEMENT_ARRAY_BUFFER, spec.indices.size(), spec.indices.data(), GL_STATIC_DRAW);
    }
    for (unsigned i = 0; i < spec.attributes.size(); i++)
    {
        GpuMeshSpec::VertexAttribute &a = spec.attributes[i];
        if (a.enable)
        {
            glEnableVertexAttribArray(i);
            glVertexAttribPointer(i, a.components, (GLenum)a.type, a.normalized ? GL_TRUE : GL_FALSE, a.stride, (void*)(intptr_t)a.offset);
        }
        else
            glDisableVertexAttribArray(i);
    }
    glBindVertexArray(0);
    info.gpuMemoryCost += spec.vertices.size() + spec.indices.size();
    info.userData = ...
}
```