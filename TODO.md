This is a personal plan of major tasks. Keep in touch with me if any commercial demonds are expected.

# 2019 Q4
- d3d11 renderer
  - [x] internal rendering context
  - [x] foreign context
  - [x] rgb rendering via hlsl
  - [x] yuv
  - [x] hdr support
  - [x] device compatibility
  - [x] new apis for d3d11, opengl(es) selection
  - [x] uwp
  - [x] d3d11 decoder 0-copy rendering
  - [x] dxva2 decoder 0-copy rendering
  - [x] cuda decoder 0-copy rendering
- [x] QuickSync(via dxva) + 0-copy rendering
- subtitle
  - [x] decode loop
  - [x] ffmpeg decoder=
- encoder
  - [x] software video encoder via ffmpeg
  - [x] save snapshot to file
- [x] study metal (WIP)
- [x] obs plugin

# 2020 Q1
- [x] multi linux target archs: aarch64, armh4, x64
- avfilter
    - [x] api
    - [x] video filters
    - [x] audio filters
    - [x] complex filters for a single track
- [ ] dart ffi example for flutter. (**opensource**)
- metal
  - [x] RenderAPI
  - [x] internal rendering context
  - [x] foreign context
- encoder
  - [x] software video encoder via ffmpeg
  - [x] software audio encoder via ffmpeg
- v4l2m2m
  - [x] decoder
  - [ ] 0-copy rendering via drm
- avglue module (ffmpeg support in mdk) becomes open-source

# 2020 Q2
- metal
  - [x] shader
  - [x] rgb rendering
  - [x] yuv
  - [x] zero copy rendering for gpu decoders
  - [x] hdr
  - [x] iOS
- [x] more platform native examples (**opensource**)
- [x] HDR improve
  - [x] consistent result for all decoders and renderers
  - [x] bt2390
- vulkan
  - [x] loader
  - [x] RenderAPI
  - [x] internal render context
  - [x] foreign context

# 2020 Q3

- Vulkan
  - [ ] WSI
    - [x] win32
    - [x] apple
    - [x] android (bug)
    - [ ] xlib
    - [ ] xcb
    - [ ] wayland
  - [x] shaders
  - [x] rgb renderer
  - [x] yuv renderer
  - [x] hdr
  - [x] snapshot
  - [ ] swdec direct rendering
  - [ ] interop
    - [ ] d3d11=>vk
    - [ ] cuda=>vk
    - [ ] drm=>vk
    - [ ] anativewindow=>vk
- encoder
  - [ ] frame writer
  - [ ] hardware encoder via ffmpeg
  - [ ] videotoolbox
  - [ ] MFT
  - [ ] mediacodec
  - [ ] nvenc
  - [ ] qsv
  - [ ] zero copy

# 2020 Q4
- transcoder
- RHI (**maybe another opensource project**)
  - [ ] unified render pipeline
  - [ ] shaders
- [ ] android new 0-copy rendering solution
- [ ] sub pictures (watermark etc.)
- subtitle
  - [ ] internal subtitle tracks
  - [ ] external tracks
  - [ ] libass renderer
  - [ ] image tracks
  - [ ] opengl, d3d11 batch rendering
  - [ ] text, render api for user
  - [ ] text encoding detect and convert
- camera
- screen capture
- window capture
- audio capture
- offline cache
- Timed media tracks (win, w3c)
  - [ ] apis
- media edit
    - [ ] apis (ms, apple)
- filter graph (**maybe another opensource project**)
    - [ ] graph, like sg
    - [ ] sw filters
    - [ ] hw filters

# 2021 Q1
- [ ] reverse playback
- refactor 0-copy rendering
- MediaSource like api
- deinterlace
  - [ ] sw
  - [ ] gpu