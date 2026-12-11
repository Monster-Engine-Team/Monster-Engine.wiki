# Monster Engine

C++23 game engine. Windows, Visual Studio 2022, CMake.
Draws with Vulkan 1.4 by default, OpenGL 4.3 as fallback. Physics on Bullet, sound on OpenAL Soft, entities on EnTT.

## Start here

1. [Getting Started](Getting-Started): build, run a sample, write a first app.
2. [Architecture](Architecture): folders, modules, one frame step by step.
3. [Scene and entities](Scene): how game objects work.

## Pages

| Area | Pages |
|------|-------|
| Core | [Application and layers](Application), [Input](Input), [Events](Events), [Console](Console) |
| ECS | [Scene and entities](Scene), [Built-in components](Components) |
| Rendering | [Renderer](Renderer), [Materials](Materials), [Lighting](Lighting), [Sky and air](Sky), [Post-process](Post-Process), [Level of detail](Level-Of-Detail), [Cluster geometry](Cluster-Geometry), [Graphics backends](Backends) |
| Systems | [Animation](Animation), [Physics](Physics), [Audio](Audio), [Navigation](Navigation), [AI](AI), [UI](UI), [Resources](Resources) |
| Reference | [Environment variables](Environment-Variables), [Tools](Tools), [Decision records](https://github.com/Monster-Engine-Team/Monster-Engine/blob/dev/docs/adr/ADR-001-native-ui-consolidation.md) |

## Smallest app

```cpp
#include "engine/Application.h"
#include "engine/Layer.h"

class HelloLayer : public se::Layer {
public:
    HelloLayer() : Layer("Hello") {}
    void OnUpdate(float dt) override { /* game logic */ }
};

int main() {
    se::ApplicationSpecification spec;
    spec.Name = "Hello";
    se::Application app(spec);
    app.PushLayer<HelloLayer>();
    return app.Run();
}
```

Window opens, `OnUpdate` runs every frame, Escape closes.
