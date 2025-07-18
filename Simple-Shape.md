**Bare minimum example to produce a simple quad shape using version `0.1.0` and above.**

```javascript
import { Device, Shaders, Shape } from "uwal";

const canvas = document.createElement("canvas");
document.documentElement.appendChild(canvas );

const Renderer = new (await Device.Renderer(canvas));
Renderer.SetCanvasSize(innerWidth, innerHeight);

const shape = new Shape();
const dpr = Renderer.DevicePixelRatio;
const ShapePipeline = new Renderer.Pipeline();

const module = ShapePipeline.CreateShaderModule(Shaders.Shape);
const halfWidth = innerWidth * dpr / 2, halfHeight = innerHeight * dpr / 2;

const pipelineDescriptor = {
    fragment: ShapePipeline.CreateFragmentState(module, "shapeFragment"),
    vertex: ShapePipeline.CreateVertexState(module, "shapeVertex",
        ShapePipeline.CreateVertexBufferLayout("position", void 0, "shapeVertex")
    )
};

shape.SetRenderPipeline(Renderer,
    await Renderer.AddPipeline(ShapePipeline, pipelineDescriptor),
    { radius: Math.min(halfWidth, halfHeight) }
);

shape.Position = [halfWidth, halfHeight];
shape.Color = [1, 1, 1, 1];

shape.Update();
Renderer.Render();
```

When this code works as expected, it will produce the following image:

![shape](https://github.com/user-attachments/assets/22862a0d-4830-4847-8254-36a69f9ba040)
