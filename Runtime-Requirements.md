## Linux Desktop

ubuntu>=14.04

- libc++1, libc++abi1: not using gnu stl because libc++ has better compatibility, tested with libc++ 3~9. previous sdks depend on glibc++ 3.4.22(g++6)
- libva version 2 or 1: libva2, libva-x11-2, libva-drm2 or libva1, libva-x11-1, libva-drm1. Running `apt install vainfo` will install these
- libasound2, libpulse0
- libdrm2
- libgbm1
- libwayland-client0
- libgl1-mesa-glx
- ffmpeg>=4.0: you may need to build yourself to run on old OSes because of F*** linux dso and symbol versioning

Optional:
- libegl1-mesa: egl context
- libvdpau1: vdpau rendering. (required by ffmpeg decoder)
- libwayland-egl1: wayland surface and egl context support
- libopenal1
- libsdl2: sdlplay example

# Raspberry Pi
- libc++: included in sdk
- libasound2
- libdrm2
- libgbm1
- libwayland-client0
- ffmpeg>=4.0: you may need to build yourself to run on old OSes because of F*** linux dso and symbol versioning

Optional:
- libwayland-egl1: wayland surface and egl context support
