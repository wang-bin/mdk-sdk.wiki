Hardware decoders in MDK support interop with GPU render APIs as shown below. 0-copy rendering avoids downloading decoded pixels to CPU memory.

## Supported Hardware Decoder and GPU Renderer API Interop

|    Decode\Render   |       OpenGL      |      OpenGL ES    |     D3D11   |  D3D12 | Metal | Vulkan |
|--------------------|-------------------|-------------------|-------------|--------|-------|--------|
|  VideoToolbox, VT  |        Y          | Y(macOS ANGLE,iOS)|     N/A     |        |  Y    | Y(IOSurface) |
|    QSV(d3d11/9)    |        Y          |     Y             |      Y      |   Y    | | |
| D3D12, MFT:d3d=12  |                   |                   |             |   Y    | | |
|  D3D11, MFT:d3d=11 |   Y(wgl ext)      | Y(eglpbuf,stream) |      Y      |   Y    | | |
|   DXVA, MFT:d3d=9  |   Y(wgl ext)      |     Y(eglpbuf)    |   Y(dxgi)   |   Y    | | |
|     CUDA, NVDEC    |        Y          |     Y(linux)      |      Y      |   Y    | | |
| VAAPI X11 display  |Y(pixmap,egl drm/drm2) |Y(GLX:pixmap,EGL drm/drm2)|N/A|  N/A  | | Y(DMA-BUF) |
| VAAPI DRM display  | Y(EGL, GLX dri3)  | Y(EGL, GLX dri3)  |     N/A     |   N/A  | | Y(DMA-BUF) |
|    VAAPI Win32     |                   |                   |             |   Y    | | |
| DRM PRIME decoders(VADRM, V4L2, rpi)| Y(EGL) |     Y(EGL)        |     N/A     |   N/A  | | Y(supported formats/modifiers) |
|    rkmpp(drm fd)   |       ?           |Y(EGL)<br>8/10bit nv12/15/20<br>w/o rga format conversion|     N/A     |   N/A  | | Y(supported DRM formats/modifiers) |
|       VDPAU        |Y(video,output,pixmap<br>EGL,GLX)| Y(EGL?, GLX pixmap)    |     N/A     |   N/A  | | |
|     AMediaCodec, MediaCodec    |        ?          | Y(surfacetexture,ahardwarebuf)|N/A| N/A  | | Y(AHardwareBuffer) |
| OH (OpenHarmony) | | Y(OH_NativeBuffer) | N/A | N/A | N/A | Y(OH_NativeBuffer) |
|       MMAL         |                   |     Y             |     N/A     |   N/A  | | |
|      CedarV        |                   |     Y(UMP)        |     N/A     |   N/A  | | |

## Vulkan

Since 0.41.0, Vulkan supports 0-copy rendering of decoder surfaces on the following platforms. Import depends on the Vulkan device, supported image formats and driver capabilities.

| Platform | Decoder and native buffer | Requirements |
|----------|---------------------------|--------------|
| Android | AMediaCodec, FFmpeg MediaCodec: AHardwareBuffer | Android API 26+, `VK_ANDROID_external_memory_android_hardware_buffer`, `VK_EXT_queue_family_foreign` and `samplerYcbcrConversion`. Use `image=1` (default when available). |
| OpenHarmony | OH: OH_NativeBuffer | `VK_OHOS_external_memory`, `VK_EXT_queue_family_foreign` and `samplerYcbcrConversion`. Use `OH:copy=0:nativebuffer=1` (defaults). |
| Apple platforms | VT, VideoToolbox: IOSurface-backed CVPixelBuffer | Vulkan implementation supporting `VK_EXT_metal_objects`. For external devices, request `VK_EXPORT_METAL_OBJECT_TYPE_METAL_DEVICE_BIT_EXT` via `VkExportMetalObjectCreateInfoEXT` in the instance creation pNext chain. |
| Linux | VAAPI and DRM PRIME frames (e.g. VADRM): DMA-BUF | Vulkan 1.1+, `VK_KHR_external_memory_fd`, `VK_EXT_external_memory_dma_buf`, `VK_EXT_image_drm_format_modifier`, `VK_EXT_queue_family_foreign`, and Vulkan 1.2+ or `VK_KHR_image_format_list`. For composed 2-plane 4:4:4 formats, use Vulkan 1.3+ or `VK_EXT_ycbcr_2plane_444_formats` with the corresponding feature enabled. Supported format/modifier combinations are driver dependent. |

MDK negotiates the required device extensions and features automatically for its own Vulkan contexts.

For application-provided Vulkan devices, pass the API version and enabled extension lists in `VulkanRenderAPI` as described in [Render API](https://github.com/wang-bin/mdk-sdk/wiki/Render-API#vulkan-devices-and-extensions). For Android Vulkan 1.0, also enable `VK_KHR_get_physical_device_properties2` and `VK_KHR_external_memory_capabilities` at instance creation, and `VK_KHR_sampler_ycbcr_conversion`, `VK_KHR_bind_memory2`, `VK_KHR_get_memory_requirements2`, `VK_KHR_maintenance1`, `VK_KHR_external_memory` and `VK_KHR_dedicated_allocation` at device creation. For Android, OHOS and Linux, provide the graphics queue family and let MDK begin and end the render pass. Native buffer import requires synchronization outside the render pass.

Use `samplerYcbcrConversion` and declare `VK_KHR_sampler_ycbcr_conversion` to enable whole-image YCbCr sampling on a supplied Vulkan device, including when the feature is core in Vulkan 1.1+. The global option `gl.yuv_sampler` (default 1) selects preferred YUV sampling. Set 0 to use separate plane sampling for DRM PRIME or driver RGB conversion for supported Android/OHOS layers.

On Apple platforms and Linux, MDK can upload host pixels when native import fails if the frame can be mapped to CPU memory. For Android and OHOS, use ByteBuffer output (`AMediaCodec:image=0:surface=0` or `OH:copy=1`) if the Vulkan device does not support native buffer import.

Linux examples:

```sh
./glfwplay -vk -platform x11 -c:v VAAPI test.mp4
./glfwplay -vk -platform wayland -c:v VAAPI:display=drm test.mp4
./glfwplay -vk -c:v VADRM test.mp4
```
