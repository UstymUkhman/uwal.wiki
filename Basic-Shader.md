Minimal example to produce a basic gradient shader using version `0.1.0` and above.

```javascript
import { Device, Shaders } from "#/index";

const Gradient = /* wgsl */`
@vertex fn vertex(@builtin(vertex_index) index: u32) -> @builtin(position) vec4f
{
    return vec4f(GetQuadCoord(index), 0, 1);
}

@fragment fn fragment(@builtin(position) position: vec4f) -> @location(0) vec4f
{
    return vec4f((vec2f(0, 1) - position.xy / resolution.xy) * vec2f(-1, 1), 0, 1);
}`;

const canvas = document.createElement("canvas");
document.documentElement.appendChild(canvas );

const Renderer = new (await Device.Renderer(canvas));
Renderer.SetCanvasSize(innerWidth, innerHeight);
const RenderPipeline = new Renderer.Pipeline();

await Renderer.AddPipeline(RenderPipeline,
    RenderPipeline.CreateShaderModule([
        Shaders.Resolution,
        Shaders.Quad,
        Gradient
    ])
);

RenderPipeline.SetBindGroups(
    RenderPipeline.CreateBindGroup(
        RenderPipeline.CreateBindGroupEntries(
            Renderer.ResolutionBuffer
        )
    )
);

RenderPipeline.SetDrawParams(6);
Renderer.Render();
```

When this code works as expected, it will produce the following image:

![shader](https://github.com/user-attachments/assets/9c3ad1c8-7029-497d-9d01-2a175cadc40c)
