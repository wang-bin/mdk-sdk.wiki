MDK supports rendering video via OpenGL and D3D11. You can choose which api to use at runtime via `Player.setRenderAPI(RenderAPI* api, void* vo_opaque = nullptr)`. More graphics apis will be supported in the future, for example vulkan and metal.

OpenGL is the default api if you don't call `setRenderAPI()`. To use another api, a concrete `RenderAPI` subclass object is required. For example to use d3d11

`
    D3D11RenderAPI ra;
    // set ra.context and ra.rtv if provided by app
    player.setRenderAPI(&ra);
`

## Create a Rendering Context Internally from Native Surface
MDK

## Use a Foreign Rendering Context Provided by User