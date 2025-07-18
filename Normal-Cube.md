**Bare minimum example to produce a normal shaded cube with using version `0.1.0` and above.**

```javascript
import { Device, PerspectiveCamera, CubeGeometry } from "uwal";
import { mat4 } from "wgpu-matrix";

const CubeShader = /* wgsl */`
struct VertexOutput
{
    @location(0) normal: vec3f,
    @builtin(position) position: vec4f
};

@group(0) @binding(0) var<uniform> projection: mat4x4f;

@vertex fn vertex(@location(0) position: vec4f) -> VertexOutput
{
    var output: VertexOutput;

    output.position = projection * position;
    output.normal = normalize(position.xyz);

    return output;
}

@fragment fn fragment(@location(0) normal: vec3f) -> @location(0) vec4f
{
    return vec4f(normalize(normal), 1.0);
}`;

const canvas = document.createElement("canvas");
document.documentElement.appendChild(canvas );

const Renderer = new (await Device.Renderer(canvas));
Renderer.SetCanvasSize(innerWidth, innerHeight);

const camera = new PerspectiveCamera();
camera.AspectRatio = Renderer.AspectRatio;
camera.RotateAxis([-1, 1, 0.4], 0.785);
camera.Position = [2.25, 2.75, 4];

const cube = new CubeGeometry();
const CubePipeline = new Renderer.Pipeline();
mat4.copy(camera.UpdateViewProjection(), cube.Transform);
const module = CubePipeline.CreateShaderModule(CubeShader);

cube.SetRenderPipeline(await Renderer.AddPipeline(CubePipeline, {
    primitive: { cullMode: "back" },
    fragment: CubePipeline.CreateFragmentState(module),
    vertex: CubePipeline.CreateVertexState(module, void 0,
        CubePipeline.CreateVertexBufferLayout(cube.PositionAttribute)
    )
}));

CubePipeline.SetBindGroups(
    CubePipeline.CreateBindGroup(
        CubePipeline.CreateBindGroupEntries(
            { buffer: cube.TransformBuffer }
        )
    )
);

cube.Update();
Renderer.Render();
```

When this code works as expected, it will produce the following image:

![cube](https://github.com/user-attachments/assets/a079c277-2883-407d-bfd1-153fec670f73)