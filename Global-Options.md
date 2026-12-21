`SetGlobalOptions(key, value)`, `GetGlobalOption(key)`. If the value is a path, for qt users it can be `QString::fromUtf8("u8 dir").toLocal8bit().toStdString()`

|key                   | value type |value range|default|description |
|----------------------|------------|-------|------------|-----------|
| MDK_KEY | string | | | license key for your commercial product |
| MDK_KEY_CODE_PAGE | string | | | license key code page used internally(windows only) |
| logLevel, log        |string<br>int<br>LogLevel| LogLevel, it's raw int value, or it's name "Error", "Warning", "Info", "Debug", "All"|Debug   | By default log is disabled, you must also call `setLogHandler()` to enable, then a custom log handler will test log level. Use setLogHandler(nullptr) once to log to std::clog, twice to disable log completely. |
| log.status  | int | 0,1,2 | 0 | log playback status, e.g. position, fps, cache size etc. 0: disable, 1: enable if log level is `all`, 2: enable |
| log.codec_list  | int | 0,1 | 1 | list all available codecs. used by android, ohos |
| log.ass  | string,int | same as `log` | "info" | libass log level, values are the same as global option `log` or `logLevel` |
|ffmpeg.loglevel or ffmpeg.log |string |quiet, panic, fatal, error, warning, info, verbose, debug, trace, or level=name|info| set global log level, or AVClass log level via `level=name`, e.g. `trace=https`. can set different `level=name` many times |
|ffmpeg.cpuflags       |string      | | | cpu flags |
|ffmpeg.jpeg_mpf | int/string | 0,1 | 0 | prefer image2 for common JPEG file extensions to preserve the entire JPEG including gain map data. Set 1 to allow FFmpeg to select the demuxer automatically when jpeg_mpf is available. |
| ${avmodule}_lib, e.g. avcodec_lib|string      |       |            |path or name of ffmpeg module, ${avmodule} can be avutil, avcodec, avformat, swscale, swresample, avfilter. See https://github.com/wang-bin/mdk-sdk/wiki/FFmpeg-Runtime#select-ffmpeg-runtime|
| ${avmodule}, e.g. avcodec |void*<br>string |       |            |handle(void*) or path(string) of ffmpeg module. See https://github.com/wang-bin/mdk-sdk/wiki/FFmpeg-Runtime#select-ffmpeg-runtime|
| avformat             |string      |key1=val1:key2=val2...|   | avformat module options, for example "fflags=nobuffer:analyzeduration=1000000" |
|ffmpeg.configuration|const char* |       |         | Get only. The most recent loaded ffmpeg module configuration |
|ffmpeg.version    |   int      |       |         | Get only. The most recent loaded ffmpeg major version |
|videoout.clear_on_stop| int<br>bool  |        | true        | clear renderer if stopped by user |
|videoout.buffer_frames| int<br>string |  Z+   |        | max buffered frames to in the renderer |
|videoout.hdr | int/string | -1,0,1 | -1 | -1: use Player.set(ColorSpace), with auto HDR for ColorSpaceUnknown. 0: force SDR. 1: auto HDR depending on display and managed graphics context capabilities, overriding Player.set(ColorSpace). |
|videoout.hdr10_metadata | int/bool | 0,1 | 1 | enable source HDR10 metadata passthrough for managed HDR output |
|videoout.flush_before_seek| int<string|0,1   | unset      | flush frames before seek. hardware decoded frames may be not ref counted, then must flush. if not set, auto detect |
|jvm, JavaVM  | void*   |   |   | `JavaVM*` **Required by android if no System.loadLibrary("mdk")**             |
|android.content.Context<br>android.app.Application | void*  |          |           | automatically set when setting JavaVM             |
|X11Display, Display*, Display | Display*  |   |   | **REQUIRED** for x11. Used by VAAPI, VDPAU 0-copy rendering. May still work without it but not recommended. [Qt example](https://github.com/wang-bin/mdk-examples/blob/632aff39d485b26af4f70646395c48a6ca8a0505/Qt/qmlrhi/VideoTextureItem.cpp#L22). You also have to ensure `XInitThread()` is called before any x11 call(Qt, glfw already does).  |
|wl_display*, wl_display | wl_display*  |   |   | Wayland display. For an external Wayland window, supply the display that owns the window before creating the graphics context. Used by VAAPI, EGL (wl_display*) and Vulkan. |
|DRMDevice | string | | | drm device path, for vaapi|
|DRMFd | int* | | | drm fd, for vaapi|
|demuxer.live_eos_timeout| int    |        | 5000       | timeout(ms) for live recorded video EOS         |
|demuxer.io| int    | 0,1,2  | 1       | 0: demuxer internal io. 1: prefer own io module. 2: always use own io module   |
|demuxer.max_errors| int |     | 0       | continue to demux the stream if error count is less than this value |
|profiler.gpu          |int<br>bool<br>string|0,1<br>true,false| 0 | sample the gpu time to render a frame. the value will be shown in the log if LogLevel::All is set |
|plugins_dir, plugins.dir|string      | |             | plugins directory. MUST set before "plugins" if not in default dirs. For qt users, value can be `QString::fromUtf8("u8 dir").toLocal8bit().toStdString()`|
|plugins               |string      |name1:name2:...|             | enable plugins, for example enable braw `SetGlobalOption("plugins", "mdk-braw")`, enable both braw and r3d `SetGlobalOption("plugins", "mdk-braw:mdk-r3d")`|
|R3DSDK_DIR           |string      | |             | R3D dlls dir. default dir is working dir. For qt users, value can be `QString::fromUtf8("u8 dir").toLocal8bit().toStdString()`|
|BRAWSDK_DIR          |string      | |             | BRAW dlls dir, optional. For qt users, value can be `QString::fromUtf8("u8 dir").toLocal8bit().toStdString()` |
| eglimage.reuse      |string/int  |0/1|  0        | reuse eglimage to improve performance. currently only works for raspberry pi mesa driver, ohos, and android AImage |
| eglimage.external   |string/int  |0/1|auto detect| use eglimage as external texture. auto enabled when required(e.g. RaspberryPi OS hevc hardware decoder). otherwise you can set 0 or 1 |
| eglimage.storage   |string/int  |0/1| 1 | for drm 0-copy rendering. prefer GL_OES_EGL_image if 0, GL_EXT_EGL_image_storage otherwise or no GL_OES_EGL_image. GL_OES_EGL_image is designed for ES, but desktop gl driver also implements it. GL_EXT_EGL_image_storage can be desktop and es, external or not. |
|gpu.tmo | string | No,BT2390,Hable,ACES | BT2390 | shader tone mapping curve. No disables highlight compression. |
|gpu.target_peak | float | 0 or positive nits | 0 | target peak luminance for PQ, HLG and extended-range shader outputs, including scRGB. Set before creating renderers. 0 uses the default peak. [Player.setMaxLuma()](https://github.com/wang-bin/mdk-sdk/wiki/Player-APIs#player-setmaxlumafloat-nits-void-vo_opaque--nullptr) overrides this value per output. |
|sdr.white | float | | 203.0 | SDR white level. It can be a different value in some gui toolkits, e.g. Qt is 100. OBS Studio default is 300 and can be changed by user in settings dialog. |
|hdr10.format|string |rgb10a2,rgba16f| rgba16f    | Metal only. Metal layer pixel format for HDR10 videos. Default is rgba16f can [let QtQuick apps support perfect HDR10 playback on macOS](https://github.com/wang-bin/mdk-examples/blob/master/Qt/qmlrhi/VideoTextureNodePriv.cpp) |
|d3d11.device|string/void*| 0,1,ID3D11Device* | 0 | set a global d3d11 device if not null, shared by decoder and renderer. if value is 1, create an internal device as global device. global device can ensure d3d11 decoded frame rendered in 0-copy mode in d3d11 renderer. |
|d3d11.copy|int/string| 0,1,-1 | -1 | when sharing resource across different devices, copy resources via gpu or not.<br>-1: auto, copy for amd(**TODO: amd 0-copy seems good for some drivers**), 0-copy otherwise.<br>0: always 0-copy.<br>1: force copy, higher copy/3d load. 0-copy mode has better performance, especially when playing multiple videos at the same time |
|d3d11.sync.kmt|int/string| 0,1 | 1 | 1: if texture copy is required for d3d11 renderer or enabled by `d3d11.copy=1`, use keyed mutex to sync resource. 0: use fence > Map > Query |
|d3d11.trace|int/string| 0,1 | 0 | trace dx11/12 objects. |
|subtitle.fonts.dir | string |  |  |extra fonts dir for subtitle renderer |
|subtitle.fonts.file | string |  |  |default subtitle font as fallback. can be an asset path for android |
|subtitle.fonts.family | string | | |default subtitle font family as fallback |
|subtitle.seek_on_switch | int/bool | 0,1 | 1 | seek to current position when switching embedded subtitle tracks |
|gl.yuv_sampler | int/string | 0,1 | 1 | prefer raw YUV sampling with GL_EXT_YUV_target in OpenGL ES and YCbCr samplers in Vulkan when supported. On Android/OHOS Vulkan, 0 allows driver RGB conversion for regular base and gain map layers. Dolby Vision and separate alpha layers still use raw YUV. On Linux Vulkan, 0 uses separate plane sampling for DRM PRIME. |
|video.decoders.hint | string | readonly| | a decoder list for each platform, hardware decoders are preferred. `player.setProperty("video.decoders", GetGlobalOption("video.decoders.hint"))` to use the value |
|avsync.audio.duration_diff |int| |800| sync to audio clock if video.duration - audio.duration <= this value |
|avsync.audio.adaptive |int| 0,1 |0| slow down audio speed if video is falling behind |
|ohimage.acquire | string | latest,next | latest | when using OHNativeBuffer on OHOS. latest requires API 22+, otherwise acquire the next image in sequence. |
|aimage.acquire | string | latest,next,next_async,next_sync | latest | when using AImageReader on Android. latest: acquire the latest image asynchronously (default). next: acquire the next image. next_async/next_sync explicitly select asynchronous/synchronous sequential acquisition. |
|aimage.images | int | positive | 32 | maximum number of acquired AImages held at a time per AImageReader on Android. Includes images held by decoders, enhancement layers and renderers. |
|surfacetexture.glcontext| int | 0,1| 0 | create a glcontext when creating SurfaceTexture w/o a valid current context |
|surfacetexture.lazy_tex| int | 0,1 | 1   | delay texture creation when creating SurfaceTexture w/o a valid current context|
|surfacetexture.attach_once| int | 0,1| 1 | when using SurfaceTexture for android. attach to gl context only once|
|resourceManager| void* | |  | ohos `NativeResourceManager*`, required by `rawfile:` protocol|
|audio.xa2.persistent| int | 0,1 | 0 | 1: do not destroy master voice and xaudio2 engine when stopped to avoid leaking audiodg handles, also speed up device switching, but will break system hibernation |
|cache.disk.io| int | 0,1 | 0 | enable disk cache |
|cache.disk.io.protocols| string |  | "http,https" | enable disk cache only for given protocols |
|cache.disk.io.dir| string |  | ${OS or app cache dir}/mdk/io | disk cache root dir |
|cache.disk.io.trunk| int |  | 256*1024 | update cache metadata if reach written bytes this size |
|gpu.gainmap.sdr | int | 0,1 | 0 | 0: apply gainmap only for hdr display. 1: always apply gainmap even for sdr display |


