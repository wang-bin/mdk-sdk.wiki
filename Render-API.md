MDK supports rendering video via OpenGL, D3D11/12, Vulkan and Metal. You can choose which api to use at runtime via `Player.setRenderAPI(const RenderAPI* api, void* vo_opaque = nullptr)`. Set null api in the rendering thread/context to release renderer resources before destroying an external graphics device (required for Vulkan).

OpenGL is the default api if you don't call [setRenderAPI()](https://github.com/wang-bin/mdk-sdk/wiki/Player-APIs#player-setrenderapiconst-renderapi-api-void-vo_opaque--nullptr). To use another api, a concrete `RenderAPI` subclass object is required. For example to use d3d11

```cpp
    D3D11RenderAPI ra;
    // set ra.context, ra.rtv if provided by app
    player.setRenderAPI(&ra);
```



# Vulkan Devices and Extensions

Since 0.41.0, Vulkan contexts created by MDK (via `updateNativeSurface()` or `createSurface()`) always create and own their instance and device. Configure them through the Render Context Creation Options in `VulkanRenderAPI`, e.g. `device_index`, `max_version`, and `debug`. MDK handles extension and feature negotiation for these contexts.

When rendering with an application-provided Vulkan device, set `instance`, `phy_device` and `device` in `VulkanRenderAPI`. To enable native frame import, also supply the enabled extension names, API version and graphics queue family:

```cpp
VulkanRenderAPI ra{};
ra.instance = instance;
ra.phy_device = physicalDevice;
ra.device = device;
ra.graphics_family = graphicsFamily;
ra.graphics_queue = graphicsQueue;
ra.max_version = instanceApiVersion; // VkApplicationInfo::apiVersion used to create the instance
ra.instance_extension_count = instanceExtensionCount;
ra.instance_extensions = instanceExtensions; // const char* const*
ra.device_extension_count = deviceExtensionCount;
ra.device_extensions = deviceExtensions; // const char* const*
// Set render target and callbacks as shown below.
player.setRenderAPI(&ra, vo_opaque);
```

The extension lists are inputs to `setRenderAPI()`. Declare the extension names enabled when creating the supplied instance and device, and enable the required features at device creation. A max_version of 0 indicates an unknown version and disables import paths that require Vulkan 1.1+, such as DMA-BUF. See [0-copy Vulkan rendering requirements](https://github.com/wang-bin/mdk-sdk/wiki/Zero-Copy-Renderer#vulkan) for the platform-specific extensions.

For Android, OHOS and Linux native buffer imports, MDK must be able to record synchronization commands before and after the render pass. Provide a valid graphics queue family and let MDK begin/end the render pass (e.g. Render To Texture). A render pass already begun by the application cannot be used for these imports.

# 4 Rendering Modes in MDK

## Render To Texture
Render target is set by user, we start render pass internally


### OpenGL

No need to call `player.setRenderAPI()` if fbo is correct

```cpp
    GLRenderAPI ra{};
    ra.fbo =;
    player.setRenderAPI(&ra, this);
```

### D3D11

```cpp
    D3D11RenderAPI ra{};
    ra.context = immediateContext; // immediateContext provied by app, can be null if rtv is not null
    ra.rtv = renderTargetView; // ID3D11Texture2D* or ID3D11RenderTargetView* provided by app, can not be null
    player.setRenderAPI(&ra);
```

To use the texture as video encoder/processer input, must ensure current draw is completed

#### IDXSync
```cpp
class __declspec(uuid("1c5a6669-0875-4212-9c0f-afefb0482146"))
IDXSync : public IUnknown
{
public:
// sync to producer, wait on consumer.
    virtual HRESULT producerReady(UINT subresource) = 0;
    virtual HRESULT consumerWait(IUnknown* pCtxOrCmdQ, UINT subresource, DWORD cpuWaitMs = 0) = 0;

// sync to consumer, wait on producer.
    virtual HRESULT consumerRelease(IUnknown* pCtxOrCmdQ, UINT subresource) = 0;
    virtual HRESULT producerWait(UINT subresource, DWORD cpuWaitMs = 0) = 0;
};

    ComPtr<IDXSync> s;
    UINT size = sizeof(IDXSync*);
    // res is ID3D11Resource
    if (SUCCEEDED(res->GetPrivateData(__uuidof(IDXSync), &size, s.ReleaseAndGetAddressOf()))) {
        s->consumerWait(immediateContext, subresource/* usually 0*/);
    }
```

### D3D12

```cpp
    D3D12RenderAPI ra{};
    ra.cmdQueue = ;
    ra.rt = ;
    player.setRenderAPI(&ra, this);
```

### Vulkan

```cpp
    VulkanRenderAPI ra{};
    ra.instance = instance;
    ra.device = device;
    ra.phy_device = physicalDevice;
    ra.graphics_family = graphicsFamily;
    // Set max_version and enabled extension lists as above for 0-copy rendering.
    ra.opaque = this;
    ra.rt = renderTargetImage;
    ra.renderTargetInfo = [](void* opaque, int* w, int* h, VkFormat* fmt, VkImageLayout* layout) {
        return 1;
    };
    ra.currentCommandBuffer = [](void* opaque) -> VkCommandBuffer{};
    player.setRenderAPI(&ra, this);
```

### Metal

```cpp
    MetalRenderAPI ra{};
    ra.texture = ;
    ra.device = ;
    ra.cmdQueue = ;
    player.setRenderAPI(&ra, this);
```

Examples:
- [OBS Studio](https://github.com/wang-bin/obs-mdk/blob/master/mdkvideo.cpp)
- [D3D11 texture in Flutter](https://github.com/wang-bin/fvp/blob/master/windows/fvp_plugin.cpp)
- [Linux OpenGL in Flutter](https://github.com/wang-bin/fvp/blob/master/linux/fvp_plugin.cc)
- [macOS/iOS MTLTexture in Flutter](https://github.com/wang-bin/fvp/blob/master/darwin/Classes/FvpPlugin.mm)
- [QtQuick RHI](https://github.com/wang-bin/mdk-examples/blob/master/Qt/qmlrhi)
- [Qt RHI Widget](https://github.com/wang-bin/mdk-examples/tree/master/Qt/rhiwidget)
- [iOS UIView Metal](https://github.com/wang-bin/HelloTriangle/blob/master/Renderer/AAPLRenderer.mm)
- [macOS/iOS MTLView in Swift](https://github.com/wang-bin/swift-mdk/blob/main/Sources/swift-mdk/Player.swift#L174)


## Render in a Foreign Render Pass
In this mode, render pass and render target are setup in user code. It's named "Foreign Context". Usually you have to render a frame in a correct context in the rendering thread of the gui toolkit or app. For example, call `Player.renderVideo()` in `QOpenGLWidget::paintGL()` or similar events for Qt Apps, in `GLSurfaceView.RendereronDrawFrame(GL10 gl)` for android apps. The callback of `Player.setRenderCallback(callback)` will be called if a new frame is ready to display, you can notify your gui toolkit or app in this callback.

You need to call only
- setVideoSurfaceSize(): frame buffer size. usually the window/surface size. call it when window/swapchain is resized
- setRenderCallback(): the callback is called when a new frame can be rendered. you can notify your rendering thread to render a frame.
**NOT REQUIRED** if rendering not driven by decoded video frames, e.g. Apple DisplayLink, Android GLSurfaceView, Qt VSync.
- renderVideo(): record draw commands


### OpenGL

No need to call `player.setRenderAPI()`, we can obtain the implicit global command queue(context)

### D3D11

To use a RenderAPI other than OpenGL, a concrete `RenderAPI` subclass object with some valid members is required.

```cpp
    D3D11RenderAPI ra{};
    ra.context = immediateContext; // immediateContext provied by app
    player.setRenderAPI(&ra);
```

**D3D12**

```cpp
    D3D12RenderAPI ra{};
    ra.cmdQueue = ...;
    ra.colorFormat = ...;
    ra.opaque = this;
    ra.currentCommandList = [](const void* opaque){ ... };
    player.setRenderAPI(&ra, this);
```

### Vulkan

```cpp
    VulkanRenderAPI ra{};
    ra.instance = instance;
    ra.device = device;
    ra.phy_device = physicalDevice;
    ra.graphics_family = graphicsFamily;
    ra.graphics_queue = graphicsQueue; // optional but recommended
    // Set max_version and extension lists as above.
    ra.opaque = this;
    ra.render_pass = vkrpnat->renderPass;
    ra.renderTargetInfo = [](void* opaque, int* w, int* h, VkFormat* fmt, VkImageLayout* layout) {
        *w = ;
        *h = ;
        *fmt = VK_FORMAT_R8G8B8A8_UNORM; // MUST match render pass
        *layout = VK_IMAGE_LAYOUT_SHADER_READ_ONLY_OPTIMAL;
        return 2;
    };
    ra.currentCommandBuffer = [](void* opaque) {};
    m_player->setRenderAPI(&ra, this);
```

### Metal

```cpp
    MetalRenderAPI ra{};
    ra.opaque = this;
    ra.currentCommand = [](const void** enc, const void** cmdBuf, const void *opaque) {
        *enc = ;
        *cmdBuf = ;
    };
    ra.device = ;
    ra.cmdQueue = ;
    ra.colorFormat =;        // MUST match render pass
    ra.depthStencilFormat =; // MUST match render pass
    player.setRenderAPI(&ra, this);
```

Examples:
- [OpenGL context created by GLFW](https://github.com/wang-bin/mdk-examples/blob/master/GLFW/glfwplay.cpp)
- [macOS CAOpenGLLayer](https://github.com/wang-bin/mdk-examples/blob/master/macOS/Player/AppDelegate.mm)
- [OpenGL context created by SDL](https://github.com/wang-bin/mdk-examples/blob/master/SDL/sdlplay.cpp)
- [QtWidgets OpenGL Context](https://github.com/wang-bin/mdk-examples/blob/master/Qt/QMDKRenderer.cpp)
- [Qt RHI Window](https://github.com/wang-bin/mdk-examples/tree/master/Qt/rhiwindow)
- [Qt Vulkan Window](https://github.com/wang-bin/mdk-examples/tree/master/Qt/vkwindow)
- [Android GLSurfaceView](https://github.com/wang-bin/mdk-android/blob/master/app/src/main/java/com/mediadevkit/mdkplayer/MainActivity.java#L164)
- [UWP CoreWindow](https://github.com/wang-bin/mdk-examples/blob/master/WindowsStore/CoreWindowCx/App.cpp)


## Render On a Platform Surface
MDK use another project [UGS](https://github.com/wang-bin/ugs) to create and drive a rendering loop for a [platform native surface](https://github.com/wang-bin/mdk-sdk/wiki/OpenGL-Support-Matrix#native-surface-to-create-a-context). Call `updateNativeSurface()` with such a surface value when surface changes, or a null value to create internally. A null value also works for X11 `Window` or `wl_egl_window*` or `gbm_surface*` on linux, `EGL_DISPMANX_WINDOW_T*` on raspberry pi(legacy driver).

No need to call `setRenderCallback()` and `renderVideo()`.

On Linux, pass the correct native surface type when using an external X11 or Wayland window. For the window-only API, supply `SetGlobalOption("X11Display", display)` for X11 or `SetGlobalOption("wl_display*", display)` for Wayland. The Wayland display must own the window. For Vulkan on Wayland, pass a `wl_surface*`.

To use a RenderAPI other than OpenGL, a concrete `RenderAPI` with default initialized members is enough. For example a D3D11RenderAPI requires `context` and `rtv` member can be null. But you can also set RenderAPI `Render Context Creation Options` fields(see RenderAPI.h comments). And [setRenderAPI()](https://github.com/wang-bin/mdk-sdk/wiki/Player-APIs#player-setrenderapiconst-renderapi-api-void-vo_opaque--nullptr) MUST be called before the first `Player.updateNativeSurface()`

```cpp
    D3D11RenderAPI ra;
    player.setRenderAPI(&ra);
    // ...
    player.updateNativeSurface(....);
```

Examples:
- [X11 Window + OpenGL](https://github.com/wang-bin/mdk-examples/blob/master/Native/x11play.cpp)
- [GLFW window + D3D11/Metal/OpenGL/Vulkan](https://github.com/wang-bin/mdk-examples/blob/master/GLFW/glfwplay.cpp)
- [macOS NSView OpenGL](https://github.com/wang-bin/mdk-examples/blob/master/macOS/Player/AppDelegate.mm)
- [UWP XAML SwapChainPanel](https://github.com/wang-bin/mdk-examples/tree/master/WindowsStore/XamlCx)
- [Android Surface from SurfaceTexture in Flutter](https://github.com/wang-bin/fvp/blob/master/android/fvp_plugin.cpp)
- [Android Surface from SurfaceView](https://github.com/wang-bin/mdk-android/blob/master/sdk/src/main/cpp/MDKPlayerJNI.cpp)

## Render On a Surface Created Internally
Use `Player.createSurface()` to create variant kinds of surface supported by current OS.

To use a RenderAPI other than OpenGL, a concrete `RenderAPI` with default initialized members MUST be set via `setRenderAPI()` before `createSurface()`

examples:
- https://github.com/wang-bin/mdk-examples/blob/master/Native/mdkplay.cpp
