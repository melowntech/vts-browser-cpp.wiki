# Rendering

The call to `Map::renderTick` only prepares the data, but does not actually render them.
That is left to the application.

Structure `DrawTask` has the required data for a single draw.

The field `DrawTask::mesh` is always valid and is the value set in the field `ResourceInfo::userData`, which should uniquely identify the mesh previously loaded.

Field `DrawTask::texColor`, if valid, is identifier for a color texture. If it is not valid, field `DrawTask::color` should be used as a uniform flat color for the whole mesh instead.

Field `DrawTask::texMask`, if valid, is used to mask out transparent parts of the mesh.

Field `DrawTask::externalUv`, if true, signals the application to use second set of uv coordinates.

Field `DrawTask::transparent`, if false, signals the application that there are no semitransparent pixels, which may be used for some optimizations.

Field `DrawTask::mvp` is 4*4 MVP matrix for position transformations.

Field `DrawTask::uvm` is 3*3 matrix for uv coordinates transformations.

Example rendering using OpenGL:
```c++
void drawVtsTask(DrawTask &t)
{
    if (t.texColor)
    {
        // bind a shader for rendering with a texture
        // configure it using t.mvp, t.uvm, etc.
        if (t.texMask)
        {
            // enable mask in the shader
            glActiveTexture(GL_TEXTURE0 + 1);
            // bind texture from t.texMask
        }
        else
        {
            // disable mask in the shader
        }
        glActiveTexture(GL_TEXTURE0 + 0);
        // bind color texture from t.texColor
        // use alpha from t.color[3]
    }
    else
    {
        // bind a shader for rendering with flat color
        // configure it using t.mvp, t.uvm, etc.
        // use t.color
    }
    // draw t.mesh
}

for (DrawTask &t : map.draws().draws)
    drawVtsTask(t);
```