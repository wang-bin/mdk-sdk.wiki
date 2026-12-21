All SDKs depends on FFmpeg 4.0+, which is included in SDK package except for linux desktop.

## Android
sdk package: [mdk-sdk-android.7z](https://sourceforge.net/projects/mdk-sdk/files/nightly/mdk-sdk-android.7z/download)
- API level >= 21, i.e. android 5.0+. <del> 32 bit: API level >= 19, i.e. android 4.4+ </del>
- Vulkan 0-copy rendering requires API level >= 26 and a device with the [required Vulkan extensions](https://github.com/wang-bin/mdk-sdk/wiki/Zero-Copy-Renderer#vulkan).

Optional:
- libass.so: to support text subtitles. Already bundled in sdk package. You can delete libass.so from mdk-sdk to disable text subtitles.
- [libdav1d.so](https://sourceforge.net/projects/mdk-sdk/files/deps/dep.7z/download): to support av1. You can download from https://sourceforge.net/projects/mdk-sdk/files/deps/dep.7z/download and it's in `dep/lib/android` dir

## OpenHarmony
sdk package: [mdk-sdk-ohos.7z](https://sourceforge.net/projects/mdk-sdk/files/nightly/mdk-sdk-ohos.7z/download)
- API >= 12, i.e. system version >= 5.0.0
- Vulkan 0-copy rendering requires the [native buffer import extensions](https://github.com/wang-bin/mdk-sdk/wiki/Zero-Copy-Renderer#vulkan).


## iOS
sdk package: [mdk-sdk-iOS.tar.xz (including dSYMs)](https://sourceforge.net/projects/mdk-sdk/files/nightly/mdk-sdk-iOS.tar.xz/download) or [mdk-sdk-apple.tar.xz (contains all apple platforms)](https://sourceforge.net/projects/mdk-sdk/files/nightly/mdk-sdk-apple.tar.xz/download)

iOS >= 8.0, arm64

Optional:
- [ass.framework](https://nightly.link/wang-bin/devpkgs/workflows/build/main/libmdk-dep.zip) to support text subtitles. You can download from https://sourceforge.net/projects/mdk-sdk/files/deps/dep.7z/download or https://nightly.link/wang-bin/devpkgs/workflows/build/main/libmdk-dep.zip and extract dep.7z, it's in `dep/lib/iOS` dir
- [dav1d.framework](https://nightly.link/wang-bin/devpkgs/workflows/build/main/libmdk-dep.zip) to support av1. You can download from https://sourceforge.net/projects/mdk-sdk/files/deps/dep.7z/download or https://nightly.link/wang-bin/devpkgs/workflows/build/main/libmdk-dep.zip and extract dep.7z, it's in `dep/lib/iOS` dir


## visionOS
sdk package: [mdk-sdk-visionOS.tar.xz (including dSYMs)](https://sourceforge.net/projects/mdk-sdk/files/nightly/mdk-sdk-visionOS.tar.xz/download) or [mdk-sdk-apple.tar.xz (contains all apple platforms, only iOS and macOS have dSYMS)](https://sourceforge.net/projects/mdk-sdk/files/nightly/mdk-sdk-apple.tar.xz/download)

Optional:
- [ass.framework](https://nightly.link/wang-bin/devpkgs/workflows/build/main/libmdk-dep.zip) to support text subtitles. You can download from https://sourceforge.net/projects/mdk-sdk/files/deps/dep.7z/download or https://nightly.link/wang-bin/devpkgs/workflows/build/main/libmdk-dep.zip and extract dep.7z, it's in `dep/lib/visionOS` dir
- [dav1d.framework](https://nightly.link/wang-bin/devpkgs/workflows/build/main/libmdk-dep.zip) to support av1. You can download from https://sourceforge.net/projects/mdk-sdk/files/deps/dep.7z/download or https://nightly.link/wang-bin/devpkgs/workflows/build/main/libmdk-dep.zip and extract dep.7z, it's in `dep/lib/visionOS ` dir


## tvOS
sdk package: [mdk-sdk-tvOS.tar.xz (including dSYMs)](https://sourceforge.net/projects/mdk-sdk/files/nightly/mdk-sdk-tvOS.tar.xz/download) or [mdk-sdk-apple.tar.xz (contains all apple platforms, only iOS and macOS have dSYMS)](https://sourceforge.net/projects/mdk-sdk/files/nightly/mdk-sdk-apple.tar.xz/download)

tvOS >= 11.0, arm64

Optional:
- [ass.framework](https://nightly.link/wang-bin/devpkgs/workflows/build/main/libmdk-dep.zip) to support text subtitles. You can download from https://sourceforge.net/projects/mdk-sdk/files/deps/dep.7z/download or https://nightly.link/wang-bin/devpkgs/workflows/build/main/libmdk-dep.zip and extract dep.7z, it's in `dep/lib/tvOS` dir
- [dav1d.framework](https://nightly.link/wang-bin/devpkgs/workflows/build/main/libmdk-dep.zip) to support av1. You can download from https://sourceforge.net/projects/mdk-sdk/files/deps/dep.7z/download or https://nightly.link/wang-bin/devpkgs/workflows/build/main/libmdk-dep.zip and extract dep.7z, it's in `dep/lib/tvOS` dir


## macOS
sdk package: [mdk-sdk-macOS.tar.xz (including dSYMs)](https://sourceforge.net/projects/mdk-sdk/files/nightly/mdk-sdk-macOS.tar.xz/download) or [mdk-sdk-apple.tar.xz (contains all apple platforms)](https://sourceforge.net/projects/mdk-sdk/files/nightly/mdk-sdk-apple.tar.xz/download)

x86_64 macOS 10.9+, arm64 macOS 11.0+

Optional:
- MoltenVK or Vulkan SDK. IOSurface 0-copy rendering requires VK_EXT_metal_objects.
- libass.9.dylib or libass.dylib: to support text subtitles. already bundled in sdk package.
- [libdav1d.dylib, libdav1d.[5-7].dylib](https://sourceforge.net/projects/mdk-sdk/files/deps/dep.7z/download): to support av1. You can download from https://sourceforge.net/projects/mdk-sdk/files/deps/dep.7z/download and it's in `dep/lib/macOS` dir
- X11(xquartz), pulseaudio: test only, x86_64 only

## Windows Desktop
sdk package: [mdk-sdk-windows.7z](https://sourceforge.net/projects/mdk-sdk/files/nightly/mdk-sdk-windows.7z/download)

Vista~Win10.
- vcrt 14.0+, ucrt, vcruntime140_1.dll(x64 only), msvcp140: required by default build, not LTL build. If not exists or version is too low to run, [download and install](https://aka.ms/vs/16/release/VC_redist.x64.exe) 
They can also be installed via install.bat in mdk-sdk
- [xaudio2 driver](https://sourceforge.net/projects/mdk-sdk/files/deps/DXSDK2010_XAudio2_redist.7z/download) (windows <= 7 only) if no sound and wrong playback speed

Optional:
- cuda
- vulkan
- ANGLE libEGL.dll, libGLESv2.dll to enable OpenGLES2/3
- libass.dll to support text subtitles. Already bundled in sdk package
- [libdav1d.dll](https://sourceforge.net/projects/mdk-sdk/files/deps/dep.7z/download) to support av1. You can download from https://sourceforge.net/projects/mdk-sdk/files/deps/dep.7z/download and it's in `dep/bin/windows` dir

## UWP
sdk package: [mdk-sdk-uwp.7z](https://sourceforge.net/projects/mdk-sdk/files/nightly/mdk-sdk-uwp.7z/download)

Optional:
- ANGLE libEGL.dll, libGLESv2.dll to enable OpenGLES2/3
- libass.dll to support text subtitles
- [libdav1d.dll](https://sourceforge.net/projects/mdk-sdk/files/deps/dep.7z/download) to support av1. You can download from https://sourceforge.net/projects/mdk-sdk/files/deps/dep.7z/download and it's in `dep/bin/WinRT` dir


## Linux Desktop, Raspberry Pi OS

sdk package: [mdk-sdk-linux.tar.xz](https://sourceforge.net/projects/mdk-sdk/files/nightly/mdk-sdk-linux.tar.xz/download)

ubuntu>=14.04(or glibc >= 2.14). may run on ubuntu12.04(glibc 2.15)

- libc++1, libc++abi1: not using gnu stl because libc++ has better compatibility, tested with libc++ 3~22
- libva version 2: libva2, libva-x11-2, libva-drm2, libva-wayland2. Running `apt install vainfo` will install these
- vaapi drivers: for example i965-va-driver[-shaders], mesa-va-driver, intel-media-va-driver[-non-free], nvidia-vaapi-driver
- libasound2, libpulse0: audio
- libdrm2
- libgbm1: gbm surface for egl context
- libwayland-client0
- libgl1-mesa-glx, libegl1-mesa: glx, egl context
- libxcb-dri3, libx11-xcb1
- liblz4-1
- ffmpeg>=4.0: 
    - **system ffmpeg(recommended for raspberry pi)** or the one in sdk. **you may need to build yourself to run on old OSes because of linux dso and symbol versioning**

Optional:
- Vulkan loader and driver for Vulkan rendering. [DMA-BUF import requirements](https://github.com/wang-bin/mdk-sdk/wiki/Zero-Copy-Renderer#vulkan) for 0-copy rendering.
- libmfx1, libvpl2: QSV decoder
- **libvdpau1: vdpau rendering. (and required by ffmpeg decoder)**
- libwayland-egl1: wayland surface and egl context support
- libopenal1
- cuda
- libass9: to support text subtitles. compatible with libass5 and above
- libdav1d: to support av1. compatible with libdav1d.so, libdav1d.so.[5-7]

## <del>Legacy Raspberry Pi</del>

<del>
**NOT RECOMMNEDED, NOT MAINTAINTED. Only for legacy brcm firmware environment(fully support hardware decode + 0-copy rendering) or VC4 environment**

sdk package: [mdk-sdk-raspberry-pi.tar.xz](https://sourceforge.net/projects/mdk-sdk/files/nightly/mdk-sdk-raspberry-pi.tar.xz/download)

all devices (or glibc >= 2.4)

- libc++: included in sdk
- libasound2: audio
- libdrm2
- libgbm1: gbm surface for egl context (VC4)
- libwayland-client0
- ffmpeg>=4.0: you may need to build yourself to run on old OSes because of F*** linux dso and symbol versioning

Optional:
- libwayland-egl1: wayland surface and egl context support (VC4)
- x11 egl, glx (VC4)
- libass9: to support text subtitles. compatible with libass5 and above
</del>

## <del>SUNXI</del>
<del>
**NOT MAINTAINED**

sdk package: [mdk-sdk-sunxi.tar.xz](https://sourceforge.net/projects/mdk-sdk/files/nightly/mdk-sdk-sunxi.tar.xz/download)

Same as Linux Desktop, plus
- https://linux-sunxi.org/CedarX
- https://linux-sunxi.org/Cedrus/libvdpau-sunxi
</del>