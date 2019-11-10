This is a personal plan of major tasks. If there are commercial demonds, contact me.

# 2019 Q4
- d3d11 renderer
  - [x] internal rendering context
  - [x] foreign context
  - [x] rgb rendering via hlsl
  - [x] yuv
  - [ ] hdr support
  - [ ] device compatibility
  - [x] new apis for d3d11, opengl(es) selection
  - [ ] uwp
  - [x] d3d11 decoder 0-copy rendering
  - [ ] dxva2 decoder 0-copy rendering
  - [ ] cuda decoder 0-copy rendering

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
- avglue module (ffmpeg support in mdk) becomes open-source

# 2020 Q1
- Timed media tracks
- metal
  - [ ] internal rendering context
  - [ ] foreign context
  - [ ] rgb rendering
  - [ ] yuv
  - [ ] zero copy rendering for gpu decoders
- encoder
  - [ ] software encoder via ffmpeg
  - [ ] hardware encoder via ffmpeg
  - [ ] videotoolbox
  - [ ] apis
- v4l2m2m
  - [ ] decoder
  - [ ] 0-copy rendering via drm

# 2020 Q2
- encoder
  - [ ] MFT
  - [ ] mediacodec
  - [ ] nvenc
  - [ ] qsv
  - [ ] zero copy
- vulkan
- deinterlace
  - [ ] sw
  - [ ] gpu

# 2020 Q3
- camera
- screen capture
- window capture
- audio capture
- MediaSource like api
- offline cache