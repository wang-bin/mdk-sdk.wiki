All SDKs depends on FFmpeg 4.0 compatible library, which is included in SDK package except for linux desktop.

## Android
API level >= 16, i.e. android 4.1+

## iOS
iOS >= 5.0

## Windows Desktop
Vista~Win10.

- vcrt 14.0+
- ucrt
- [x64] vcruntime140_1.dll. If not exists, [download and install](https://aka.ms/vs/16/release/VC_redist.x64.exe) 

They can also be installed via install.bat in mdk-sdk

Optional:
- ANGLE libEGL.dll, libGLESv2.dll
- cuda

## UWP
- ANGLE libEGL.dll, libGLESv2.dll

## macOS
macOS 10.7+

Optional:
- X11(xquartz): test only
- pulseaudio: test only

## Linux Desktop

ubuntu>=14.04(or glibc >= 2.14). may run on ubuntu12.04(glibc 2.15)

- libc++1, libc++abi1: not using gnu stl because libc++ has better compatibility, tested with libc++ 3~9. previous sdks depend on glibc++ 3.4.22(g++6)
- libva version 2 or 1: libva2, libva-x11-2, libva-drm2 or libva1, libva-x11-1, libva-drm1. Running `apt install vainfo` will install these
- libasound2: audio
- libdrm2
- libgbm1: gbm surface for egl context
- libwayland-client0
- libgl1-mesa-glx
- ffmpeg>=4.0: **you may need to build yourself to run on old OSes because of F*** linux dso and symbol versioning**

Optional:
- libegl1-mesa: egl context
- libvdpau1: vdpau rendering. (and required by ffmpeg decoder)
- libwayland-egl1: wayland surface and egl context support
- libopenal1
- libpulse0
- cuda

## Raspberry Pi
all devices (or glibc >= 2.4)

- legacy brcm firmware environment(fully support hardware decode + 0-copy rendering) or VC4 environment
- libc++: included in sdk
- libasound2: audio
- libdrm2
- libgbm1: gbm surface for egl context (VC4)
- libwayland-client0
- ffmpeg>=4.0: you may need to build yourself to run on old OSes because of F*** linux dso and symbol versioning

Optional:
- libwayland-egl1: wayland surface and egl context support (VC4)
- x11 egl (VC4)
- x11 glx (VC4)

## SUNXI
Same as Linux Desktop, plus
- https://linux-sunxi.org/CedarX
- https://linux-sunxi.org/Cedrus/libvdpau-sunxi
