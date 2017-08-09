# Rendering

A call to `Map::renderTickPrepare` takes care of some maintenance tasks that are to be done once every frame.
It also updates navigation.

Than a call to `Map::renderTickRender` prepares the data for the application to render them.
This function may be called multiple times per frame, eg. in multi-view applications or stereoscopic rendering.
Each call's camera matrix can be altered from a callback.

Structure `DrawTask` has the required data for a single draw.

The field `DrawTask::mesh` is always valid and is the value set in the field `ResourceInfo::userData`, which should uniquely identify the mesh previously loaded.

Field `DrawTask::texColor`, if valid, is identifier for a color texture. If it is not valid, field `DrawTask::color` should be used as a uniform flat color for the whole mesh instead.

Field `DrawTask::texMask`, if valid, is used to mask out transparent parts of the mesh.

Field `DrawTask::externalUv`, if true, signals the application to use second set of uv coordinates.

Field `DrawTask::flatShading`, if true, signals the application to render the mesh with flat shading modulated by the `DrawTask::color`.

Field `DrawTask::mvp` is 4*4 MVP transformation matrix.

Field `DrawTask::uvm` is 3*3 matrix for uv coordinates transformations.

Example rendering using OpenGL:
```c++
void drawVtsTaskSurface(const vts::DrawTask &t)
{
    // bind a shader for rendering with a texture
    shaderSurface->bind();
    // configure it using t.mvp, t.uvm, etc.
    shaderSurface->uniformMat4(0, t.mvp);
    shaderSurface->uniformMat3(2, t.uvm);
    shaderSurface->uniform(3, (int)(t.externalUv));
    shaderSurface->uniformVec4(4, t.color);
    shaderSurface->uniform(7, (int)t.flatShading);
    if (t.flatShading)
    {
        // flat shading requires different matrix
        shaderSurface->uniformMat4(1, (float*)mv.data());
    }
    if (t.texMask)
    {
        shaderSurface->uniform(5, 1);
        // bind texture from t.texMask
        glActiveTexture(GL_TEXTURE0 + 1);
        ((GpuTextureImpl*)t.texMask.get())->bind();
        glActiveTexture(GL_TEXTURE0 + 0);
    }
    else
        shaderSurface->uniform(5, 0);
    // bind texture from t.texColor
    GpuTextureImpl *tex = (GpuTextureImpl*)t.texColor.get();
    tex->bind();
    // grayscale textures require special care
    shaderSurface->uniform(6, (int)tex->grayscale);
    // draw t.mesh
    GpuMeshImpl *m = (GpuMeshImpl*)t.mesh.get();
    m->bind();
    m->dispatch();
}
```