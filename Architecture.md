## Folders

| Folder | What |
|--------|------|
| `engine/include/engine/<module>` | Public headers. Include as `"engine/<module>/X.h"`. |
| `engine/src/<module>` | Sources, same layout as the headers. |
| `engine/src/gfx/vkgl` | Vulkan backend (OpenGL calls run on Vulkan). |
| `engine/third_party` | Bullet, EnTT, GLFW, ImGui, assimp, OpenAL Soft, RmlUi, METIS, meshoptimizer... |
| `engine/tools/lod_tool` | `se_lod_tool`, level-of-detail report for a model file. |
| `libs/mmath` | Math library. |
| `assets` | Shaders, fonts, models, textures, maps. Copied next to each app at build. |
| `apps` | Samples: `third_person_game`, `animation_test`, `ssgi_test`. |
| `tools` | `editor` (the editor, the hub, the MCP server, the player), `map_editor`, `ui_editor`. |
| `docs` | This wiki's source. `docs/planning` and `docs/notes` stay out of the wiki. |

Everything sits in namespace `se`. Sub-namespaces: `se::anim`, `se::nav`, `se::ai`, `se::ui`.

## Modules

| Module | Job | Page |
|--------|-----|------|
| core (root files, `core/`) | App, window, layers, time, threads, disk cache, log | [Application](Application) |
| `input`, `events`, `console` | Keys, mouse, gamepad, event bus, dev console | [Input](Input), [Events](Events), [Console](Console) |
| `ecs` | Scene, entities, components, render system | [Scene](Scene) |
| `renderer`, `gfx` | Deferred PBR renderer, passes, LOD, backends | [Renderer](Renderer) |
| `animation` | Skinned models, clips, blend spaces, layers, IK | [Animation](Animation) |
| `physics` | Bullet world, rigidbodies, raycasts, rope, waves | [Physics](Physics) |
| `audio` | 3D sound, reverb, acoustic probes | [Audio](Audio) |
| `navigation`, `ai`, `gameplay` | Grid pathfinding, state trees, character + controllers | [Navigation](Navigation), [AI](AI) |
| `ui` | Native UI, HUD, world-space text, RmlUi | [UI](UI) |
| `resources`, `assets` | Models, textures, materials, `.mstmap` maps | [Resources](Resources) |
| `debug`, `perf` | Debug lines, profiler, perf overlay | |

## One frame

`Application::Run()` loop:

1. `Time::Update(dt)`: `dt` clamped to 0.001..0.1 s.
2. `InputManager::Update()`, window events, `EventBus::dispatch()`.
3. `Renderer::BeginFrame()`, clear.
4. Every layer `OnUpdate(dt)`, bottom to top.
5. Every layer `OnRender()`, bottom to top. A layer calls `scene->OnRender()` here.
6. Perf overlay, `Renderer::EndFrame()`, swap.

Inside `scene->OnRender()` (see [Renderer](Renderer)):

```
shadows (sun cascades, spot, omni) -> G-buffer -> SSAO / SSGI / bounce
-> lit scene -> sky -> glass -> particles
-> atmosphere -> volumetric -> clouds -> underwater -> depth of field
-> motion blur -> bloom -> color grading -> tonemap -> FXAA
```

## Rules of thumb

- One active scene: `Application::Get().SetActiveScene(&scene)`.
- Escape closes the app unless the console is open.
- `SE_LOG_INFO` / `SE_LOG_DEBUG` print in Debug builds only. `SE_LOG_WARN` and up always print.
