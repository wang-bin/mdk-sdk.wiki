## About SDK for Raspberry Pi

[Legacy 32bit sdk for rpi](https://sourceforge.net/projects/mdk-sdk/files/nightly/mdk-sdk-raspberry-pi.tar.xz/download) is cross built by latest clang release with [modified rpi1 sysroot](https://sourceforge.net/projects/avbuild/files/raspberry-pi/raspberry-pi-sysroot.tar.xz/download) and [ffmpeg with userland mmal](https://sourceforge.net/projects/avbuild/files/raspberry-pi/ffmpeg-master-raspberry-pi-clang-lite.tar.xz/download).

RECOMMEND to use generic [linux arm64 sdk](https://sourceforge.net/projects/mdk-sdk/files/nightly/mdk-sdk-linux.tar.xz/download) for rpi3/4


pi 4: ALSA_DEVICE=sysdefault

> legacy sdk warning: clang >= 9 result dso can not be loaded on rpi1, maybe there is a bug in lld

### Runtime Requirements
- legacy sdk: glibc 2.12 (ubuntu 12.04)
- gapless playback hardware decoders may requires 256M GPU memory

### Supported Graphics APIs:
- OpenGL
- OpenGL ES2/3

### Hardware Decoders
- mmal: builtin mmal decoder implementation
- MMAL: FFmpeg mmal decoder implementation
- V4L2M2M: or "FFmpeg:hwaccel=v4l2m2m"
- **FFmpeg:hwcontext=drm:external=rgb**: use the latest RaspberryPi OS system ffmpeg

### BRCM Firmware Environment
In legacy driver environment, hardware decoder (MMAL, mmal) supports zero copy rendering in GLES2 and has the best performance
- legacy driver gles2 in window example: ./window -c:v MMAL test.mp4

### VC4/6 environment

In mesa vc4/6 driver environment(fake/full kms), MMAL hardware decoder is available, but zero copy rendering is not
- vc4/6 egl+es2: LD_PRELOAD=libX11.so.6 ./window -c:v MMAL test.mp4 # if not link against libX11(except weak) or libpulse
- vc4/6 glx: GL_ES=0 LD_PRELOAD=libGL.so.1 ./window -c:v MMAL test.mp4 # if not link against libGL or libOpenGL
- vc4/6 wayland: ./window -c:v MMAL test.mp4  # assume weston is running in x11 or CLI mode via weston-launch
- vc4/6 gbm: ./window -surface gbm -c:v MMAL test.mp4  # assume weston is running # in CLI mode

In the latest RaspberryPi OS, system ffmpeg or https://github.com/jc-kynesim/rpi-ffmpeg supports v4l2m2m decoder and hevc hardware decoder, both can produce drm_prime frames. It's better to use OpenGLES + EGL.

- ./glfwplay -c:v V4L2M2M,FFmpeg:hwcontext=drm -gl test.mp4


NOTE: if run in an x11 terminal, displaying log in the terminal may slow down video rendering, either redirect log or disable log