# Tone Map to SDR
It's the default. You can also call `Player.set(ColorSpaceBT709)` to set SDR target. Supported by all renderers

# scRGB and Extended Linear sRGB

On windows it's recommended and confirmed to work perfectly. D3D11/12 renderer is required. https://learn.microsoft.com/en-us/windows/win32/direct3darticles/high-dynamic-range#option-1-use-fp16-pixel-format-and-scrgb-color-space

```cpp
player.set(ColorSpaceSCRGB);

// render target pixel format MUST be rgba16f

```

examples:
- `glfwplay.exe -colorspace scrgb -d3d11 -c:v MFT:d3d=11,CUDA,FFmpeg,dav1d test.mp4`
- `glfwplay.exe -colorspace scrgb -d3d12 -c:v MFT:d3d=11,CUDA,FFmpeg,dav1d test.mp4`
- [qt rhi](https://github.com/wang-bin/mdk-examples/blob/master/Qt/qmlrhi/VideoTextureNodePriv.cpp) set environment var `QSG_RHI_HDR=scrgb`
- [OBS Studio Plugin](https://github.com/wang-bin/obs-mdk)


# HDR10 Metadata Passthrough

Use `Player.set(ColorSpaceUnknown)` to select HDR output automatically when supported by the display and graphics context. On Windows, this requires an MDK-created graphics context via `updateNativeSurface()`. Use `Player.set(ColorSpaceBT2100_PQ)` for a fixed HDR10 output color space, including SDR-to-HDR conversion. MDK-managed output (including a supplied `CAMetalLayer` via `MetalRenderAPI.layer`) can forward source HDR10 metadata when `videoout.hdr10_metadata` is enabled. For other application-managed swapchains, configure the color space and HDR metadata in the application.

- [x] Metal: `MetalRenderAPI.layer` must be provided. [example code](https://github.com/wang-bin/SPV/blob/main/SPV/ViewController.swift#L100)
- [x] D3D11/12
- [x] Vulkan
- [x] EGL

examples:
- `glfwplay.exe -d3d11 -c:v MFT:d3d=11,CUDA,FFmpeg,dav1d test.mp4`
- `glfwplay.exe -colorspace bt2100 -d3d11 -c:v MFT:d3d=11,CUDA,FFmpeg,dav1d test.mp4`
- `glfwplay.exe -metal -c:v VT,FFmpeg,dav1d test.mp4`
- `glfwplay.exe -colorspace bt2100 -metal -c:v VT,FFmpeg,dav1d test.mp4`
- [qt rhi](https://github.com/wang-bin/mdk-examples/blob/master/Qt/qmlrhi/VideoTextureNodePriv.cpp) set environment var `QSG_RHI_HDR=hdr10`

# HDR Target Luminance

Since 0.41.0, the target peak of PQ, HLG and extended-range shader outputs can be set in nits. For example, for an scRGB output with a 1000-nit target:

```cpp
player.set(ColorSpaceSCRGB);
player.setMaxLuma(1000.0f);
```

- `SetGlobalOption("gpu.target_peak", 1000.0f)` before creating renderers sets the default target for all outputs.
- `player.setMaxLuma(nits, vo_opaque)` overrides the target for the given output and takes effect on the next draw, including when paused. Pass 0 to return to the global setting.
- The default global target of 0 uses the output color space's default peak. Extended-range outputs preserve highlight headroom by default.
- scRGB uses 80 nits per linear unit. Extended linear sRGB, Display P3 and linear BT.2020 use `sdr.white` nits (default 203) per linear unit.

The target controls shader tone mapping. Set `SetGlobalOption("gpu.tmo", "No")` to disable highlight compression. Hardware VideoProcessor conversions do not use the target. Managed HDR10 outputs can still forward the source HDR10 metadata when `videoout.hdr10_metadata` is enabled.

# Dolby Vision
- Profile 5 and profile 7 FEL is supported by all renderers, i.e. OpenGL, D3D11/12, Metal and Vulkan renderer.
- Dolby vision dynamic metadata parsing is supported for all decoders. For FFmpeg software decoder(hevc, av1 etc.) and hwaccels(d3d11va, d3d12va, nvdec, vulkan, vaapi, vdpau etc.), metadata is parsed by FFmpeg. For FFmpeg external decoders(qsv, cuvid, mediacodec, v4l2m2m etc.) and mdk builtin decoders(MFT, CUDA, AMediaCodec, VT etc.), metadata is parsed by mdk.
- Support SDR and HDR10 display
- For separate base/enhancement tracks, FFmpeg with Dolby Vision stream group support (libavformat 62.19.100+) is required.

Currently only LLDV is supported, i.e. dolby vision metadata is processed by decoder and renderer, not display.

# HDR Gain Maps

JPEG images with HDR gain maps are supported by the Metal, OpenGL/ES, Vulkan and D3D11/12 renderers. The builtin JPEG parser supports ISO 21496-1, Adobe/Google XMP and Apple XMP metadata. Gain maps are applied to HDR output by default. Set `SetGlobalOption("gpu.gainmap.sdr", 1)` to apply them to SDR output as well, or decoder property `gainmap=0` to disable gain map decoding.

Since 0.41.0, MDK also supports separate gain map streams from FFmpeg, including ISO 21496-1 JPEGs demuxed by `jpeg_mpf`. MDK prefers `image2` for common JPEG file extensions (.jpg, .jpeg, .jpe, .jfif) when `jpeg_mpf` is available, so the builtin parser can read the complete image. To allow FFmpeg to auto-select the demuxer, set `SetGlobalOption("ffmpeg.jpeg_mpf", 1)`. You can also explicitly select an input format via player property `avformat.input`.

See [Decoders](https://github.com/wang-bin/mdk-sdk/wiki/Decoders#all-decoders) for enhancement-layer decoder options.
