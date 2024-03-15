FFmpeg is heavily used in some mdk modules, for example demuxer, muxer and software decoder. mdk main library does not depends on ffmpeg, and all modules can be implemented by platform dependent APIs. Previously, [ffmpeg](https://github.com/wang-bin/avbuild)(LGPL) static libraries are linked into mdk-avglue plugin. Since v0.4.0, ffmpeg is loaded dynamically by default(except iOS), and avglue module is merged into main library(default). There are some benefits:

1. Reduce the whole size. If FFmpeg exists in system, for example linux distributions, or already used somewhere else in your app, then the existing ffmpeg runtime can be reused. The size of app can be decreased considerably, from 5M to 40M.
2. SDK can be used on more platforms. Linux library versioning and symbol versioning are not friendly to developers to make softwares compatible on different distributions. FFmpeg hardware accelerated codec VA-API depends on libva, whose major version changed before. On ubuntu 16.04 LTS, it's libva.so.1, but on 18.04 LTS, it becomes libva.so.2. So to support both OSes, there must be 2 mdk-avglue binaries. If ffmpeg is loaded at runtime, user can decide to build ffmpeg against each OS.
3. Support different Abi incompatible major versions(since 0.12.0). FFmpeg version 4.0 ~ 7.0 are all supported. The build version is loaded by default, and will try alternative version if failed.


### Select FFmpeg Runtime

Since v0.4.0, a single ffmpeg share library is included in sdk, and will be loaded at runtime. You can use this if no special demand. MDK is compatible with ffmpeg 4.0 or later. To use system ffmpeg libraries, or the ones in your app,  you can
- delete ffmpeg runtime in sdk
- If existing ffmpeg libraries are in library loading search dirs, and their names are standard, then they will be loaded automatically.
- Otherwise, you can choose one of 
    - set environment vars `AVUTIL_LIB`, `AVCODEC_LIB`, `AVFORMAT_LIB`, `AVFILTER_LIB`, `SWRESAMPLE_LIB` and `SWSCALE_LIB` with ffmpeg module path.
    - call `SetGlobalOption(key, value)` once(usually before other mdk calls), where `key` is `avutil_lib`, `avcodec_lib`, `avformat_lib`, `avfilter_lib`, `swresample_lib` and `swscale_lib`, value is corresponding path/filename. For example `SetGlobalOption("avutil_lib", "/opt/lib/libavutil.so.56")`. The `key`  can also have no **_lib** suffix since 0.16.1.
    - call `SetGlobalOption(key, value)` once(usually before other mdk calls), where `key` is `avutil`, `avcodec`, `avformat`, `avfilter`, `swresample` and `swscale`, value is corresponding module hande(from `dlopen()`, `GetModuleHandle()` or `LoadLibrary()`) of type `void*`, or library path/filename(since 0.16.1). For example `SetGlobalOption("avutil", (void*)avutil_handle)`. You may need `RTLD_NOLOAD` for macOS 10.15+ and link your own ffmpeg libs.


Once ffmpeg is loaded, `SetGlobalOption(key, value)` can be called again if you need.

### Runtime Lookup

If ffmpeg any module is not set manually by environment vars or `SetGlobalOption(key, value)`, it's searched in the following order

dir: current mdk module dir > mdk framework dir(apple) > system default search dir
file name(before 0.12.0): single ffmpeg library w/ version > single ffmpeg library w/o version > ffmpeg module w/ version > ffmpeg modules w/o version(last)
file name(since 0.12.0): in each dir load single ffmpeg library > ffmpeg module library, library version is build version > alternative version > no version. iterate dirs first.

For example, on windows, mdk will search avutil like this
- before 0.12.0: `ffmpeg-4.dll and ffmpeg.dll in mdk.dll dir=>avutil-56.dll in mdk.dll dir=>ffmpeg-4.dll and ffmpeg.dll in %PATH%=>avutil-56.dll in %PATH%=>avutil.dll in mdk.dll dir=> avutil.dll in %PATH%`
- since 0.12.0(if build against ffmpeg 4.x headers): `ffmpeg-4.dll in mdk.dll dir`=>`avutil-56.dll in mdk.dll dir`=>`ffmpeg-5.dll in mdk.dll dir`=>`avutil-57.dll in mdk.dll dir`=>`ffmpeg.dll in mdk.dll dir`=>`avutil.dll in mdk.dll dir`

#### macOS
Since macOS 10.15, dlopen is not allowed in app by default, so mdk has to (weak)link against ffmpeg(libffmpeg.4.dylib) and standard ffmpeg 4.x libraries. Make sure ffmpeg libs are in mdk's rpath list(@loader_path/Libraries, @loader_path, @executable_path/../Frameworks, /usr/local/lib) so they will be automatically loaded, or you can [load manually](https://github.com/wang-bin/mdk-sdk/wiki/FFmpeg-Runtime#select-ffmpeg-runtime)


### Minimal Module Sets
The following modules are always required
- avutil
- avcodec
- avformat

Depending on the features(resample, filter) you need, other ffmpeg modules can be added.

- Build your own libffmpeg and replace the one in mdk sdk, then make symbolic links to standard ffmpeg modules such as libavutil, libavcodec if your app depends on these.

### Build FFmpeg

https://github.com/wang-bin/avbuild