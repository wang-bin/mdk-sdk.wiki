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
  - [x] ffmpeg decoder
  - [ ] internal subtitle tracks
  - [ ] external tracks
  - [ ] libass renderer
  - [ ] image tracks
  - [ ] opengl, d3d11 batch rendering
  - [ ] text, render api for user
  - [ ] text encoding detect and convert
- [ ] android new 0-copy rendering solution
- [ ] HDR improve
- [ ] reverse playback
- Timed media tracks (win, w3c)
  - [ ] apis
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
- [ ] more platform native examples (**opensource**)
- [ ] Timed media tracks
- metal
  - [x] RenderAPI
  - [x] internal rendering context
  - [x] foreign context
  - [x] shader
  - [x] rgb rendering
  - [x] yuv
  - [x] zero copy rendering for gpu decoders
  - [x] hdr
  - [x] iOS
- RHI (**maybe another opensource project**)
  - [ ] unified render pipeline
  - [ ] shaders
- encoder
  - [x] software video encoder via ffmpeg
  - [x] software audio encoder via ffmpeg
  - [ ] frame writer
  - [ ] hardware encoder via ffmpeg
  - [ ] videotoolbox
- v4l2m2m
  - [x] decoder
  - [ ] 0-copy rendering via drm
- avglue module (ffmpeg support in mdk) becomes open-source

# 2020 Q2
- encoder
  - [ ] MFT
  - [ ] mediacodec
  - [ ] nvenc
  - [ ] qsv
  - [ ] zero copy
- vulkan
  - [ ] RHI implementation
  - [ ] d3d11=>vk
  - [ ] cuda=>vk
  - [ ] drm=>vk
- deinterlace
  - [ ] sw
  - [ ] gpu
- refactor 0-copy rendering

# 2020 Q3
- transcoder
- media edit
    - [ ] apis (ms, apple)
- filter graph (**maybe another opensource project**)
    - [ ] graph, like sg
    - [ ] sw filters
    - [ ] hw filters
- camera
- screen capture
- window capture
- audio capture
- MediaSource like api
- offline cache

# 2020 Q4
- media edit
