# Video Decoders
Decoders are selected by [`Player.setDecoders(MediaType::Video, ...)`](https://github.com/wang-bin/mdk-sdk/wiki/Player-APIs#void-setdecodersmediatype-type-const-stdvectorstdstring-names), or `-c:v names` option for examples(glfwplay, mdkplay etc.)

**Decoder options/properties** can be set in decoder name with key value pairs `Player.setDecoders(MediaType::Video, {"Name:key1=val1:key2=val2"})`, or set via `Player.setProperty("video.decoder", "key1=val1:key2=val2")` to apply for all decoders

To test decoder performance and options, use [DecodeFps](https://github.com/wang-bin/mdk-examples/blob/master/Native/DecodeFps.cpp) or `framereader` program in sdk package.

Available builtin decoder names and properties are:

## All Decoders
Except BRAW, R3D, hap and nvjp2k. Properties:
- `el`: enable enhancement layer decoding, including alpha layer (HEVC, VP8/9 and independent alpha streams), gain map and Dolby Vision FEL.
  - -1(default): prefer the decoder backend, fall back to the builtin bitstream parser and/or a secondary EL decoder
  - 0: disable
  - 1: decoder backend only. no dual-decoder fallback. output format is decoder dependent, for example FFmpeg may output yuva420p if supported and recoginzed and yuv420p otherwise.
  - 2: dual decoder only
- `el.decoder`: enhancement layer decoder name if dual-decoder is used. default is `FFmpeg`. slice threading is enabled for sw el decoder by default to speedup decoding and reduce latency.
- `el.$prop_name`: apply `$prop_name` for el decoder.
- `alpha.decoder`, `fel.decoder`, `gainmap.decoder`, `mpf.decoder`: same as `el.decoder`
- `alpha`: 
    - 0, 1, 2: same as `el` property.
    - `right` or `bottom`: software decoders and hardware decoders with copy mode only. some non-standard videos put alpha data at right or bottom, this value can output frames in yuv with alpha formats(yuva420p, nv12a etc.)
- `gainmap`, `mpf`: same values as `el`, for HDR gain maps only. See [HDR Gain Maps](https://github.com/wang-bin/mdk-sdk/wiki/HDR#hdr-gain-maps).
- Independent alpha streams in HEIF/HEIC are supported with FFmpeg with alpha stream group support (libavformat 63.14.100+). Enabled by default, set `alpha=0` to disable.
- `base`: 0 or 1, decoder dependent. some decoders only accept base layer packets, e.g. MFT, then `base` is 1 by default. some decoders for exampe `CUDA` and `cuvid` will decode all layers(HEVC alpha, MV-HEVC) by default, this property for `CUDA` decoder is 1 by default too.
- `dovi`, `rpu`: parse and passthrough dolby vision metadata from hevc and av1 bitstream to video renderers. content color is wrong without metadata.
  - 0: disable
  - 1: enable only when dvvC exists, or for mpegts
  - 2(default): always enable
- `cc`: 0 or 1(default). decode closed caption from h264 and hevc streams.
- `sei`: parse SEI messages, attach rbsp of each SEI type `VideoFrame` metadata. `VideoFrame.metadata(".sei.$type")` returns it's rbsp data, e.g. user data unregistered SEI message type 5 is ".sei.5"
- `raw`: attach raw metadata. currently only support prores raw 
  - -1(default): prefer the decoder backend, fall back to the builtin bitstream parser
  - 1: parse raw metadata by decoder backend only, e.g. `VT` decoder supports raw metadata w/o parsing bitstream
  - 0: disable raw metadata
  - 2: builtin bitstream parser
- `drop`: control frame drop in decoder
  - `0`, `no`, `none`: never drop
  - `nonref`: drop non-ref frames
  - `bidir`: drop bidirectional frames
  - `noni`: drop non-intra frames
  - `nonkey`: drop non-key frames
  - otherwise: auto, drop non-ref frames when seeking

 ## `FFmpeg`
All platforms. Provides software decoding if no property is specified. You can use **system ffmpeg if version >= 4.0** because it may  provide more features, for example ffmpeg in **RaspberryPi OS** supports hevc hardware acceleteration and v4l2m2m drm prime output, mdk can benefit from it with OpenGLES(desktop GL is not suitable for hevc) contexts created by EGL(`glfwplay -gl -c:v V4L2M2M,FFmpeg:hwcontext=drm`).

It's the default decoder if no name is specified. Properties(**also for ffmpeg based hw decoders**):
   - `threads`: number of decoding threads. 0: logical cpu cores+1
   - `codec`: force a decoder codec name
   - `codec.$name`: force a decoder of codec `$name` to select a given value if there a multiple decoders for this codec, `$name` is a codec name in ffmpeg, for example `codec.aac=libfdk_aac`
   - `hwaccel`: codec name suffix, a (hardware) decoder name is `{codec}_{suffix}` will be selected. For example `FFmpeg:hwaccel=rkmpp:hwcontext=drm`.
   - `hwcontext`: AVHWDeviceType to use. the value is `av_hwdevice_get_type_name()`. For decoding in current FFmpeg version it's cuda, drm, dxva2, d3d11va, qsv, vaapi, vdpau, videotoolbox, mediacodec. Also support for a future hardware decoder with internal hwconfig method.
   - `format`: software pixel format. used by `videotoolbox` and hevc alpha. `format=yuva420p` will output alpha format for hevc alpha videos.
   - `sw_fallback`: 0(default) or 1. fallback to sw dec if hw dec error occured or not supported. Usually should be disabled, you can use a decoder list instead `Player.setDecoders(MediaType::Video, ["D3D11", "FFmpeg"])`, otherwise won't try the next decoder if failed.
   - `pool`: frame pool for direct rendering. Currently it can be "CVPixelBuffer" for Apple OSes.
   - `ignore_profile`: 0(default) or 1. ignore codec profile. may result in incorrect result(d3d11/dxva hevc) if turned on
   - `error`: int, default -1. number of decode errors allowed. -1 means unlimited. if decode error count < this value, continue to decode. decoder error usually appears when seeking mpegts(it's a bug in ffmpeg, avbuild fixed the bug, but here we set error to -1 to be compatible with official ffmpeg's bug)
   - `lowres=N`: decode at 1/2^N of the original resolution if the codec supports it (e.g. jpeg2000, mjpeg, mpeg*, dv, h263). Set this before opening the decoder, e.g. `FFmpeg:lowres=1`. Since 0.41.0, FFmpeg decoders ignore the `scale` property and keep their decode resolution independent of the renderer size.
   - other ffmpeg avcodec properties.
   - `external`: 0(default) or 1(auto detect). same as [global option](https://github.com/wang-bin/mdk-sdk/wiki/Global-Options) `eglimage.external`. It's auto enabled when required(external only formats, e.g. RaspberryPi OS hevc hardware decoder, rockchip 10bit formats, mjpeg YUYV output, all NVIDIA outputs). Can also be tested on `VAAPI` and `VADRM` decoder.
        - 1: sample as an external (rgb) texture. **OpenGLES** is required. Use drm prime or x11/dri3 pixmap as an rgb texture in renderer. 
        - 0: sample as 2D textures. for both OpenGL and ES2+
   - `storage`/`immutable`: 0, 1 or -1. same as [global option](https://github.com/wang-bin/mdk-sdk/wiki/Global-Options) `eglimage.storage` or `immutable`
        - 0: use `GL_OES_EGL_image` extension. Spec says it requires OpenGL ES, but in fact desktop OpenGL usually support this extension.
        - 1: use immutable texture storage via `GL_EXT_EGL_image_storage` extension, supports desktop OpenGL and ES3. May failed for yuv plane formats(nvidia) and then rgb format will be used. can be combine with `external`.
        - -1: try to use immutable texture storage only if `GL_OES_EGL_image` not supported.
   - `reuse`: 0(default) or 1. set 1 to reuse texture to get better performance, known to support on raspberry pi with mesa driver. also can be use with vaapi vpp=1 and 1/2 cpu load for nvidia. same as [global option](https://github.com/wang-bin/mdk-sdk/wiki/Global-Options) `eglimage.reuse`


## `R3D`
You have to enable the [plugin](https://github.com/wang-bin/mdk-r3d) via `SetGlobalOption("plugins", "mdk-r3d")` before any `Player` is created, and put R3DSDK runtime(from [official sdk](https://www.red.com/download/r3d-sdk) or download from [here](https://sourceforge.net/projects/mdk-sdk/files/deps/r3d/R3DSDK_Redistributable.7z)) to app working dir, or `SetGlobalOption("R3DSDK_DIR", "your r3d runtime dir")`. `mdk-r3d` plugin must be in the path can be dynamically loaded, for macOS, main bundle's `PlugIns/mdk` and `PlugIns` dir are searched first. To enable multiple plugins, `SetGlobalOption("plugins", "mdk-r3d:mdk-braw")`


Properties:
   - `gpu`:
     - opencl: default. should work everywhere.
     - cuda: seems slowest
     - metal: debay by metal. `decompress` must be `async` or `gpu`, `format` must be `rgb48le`, output is `rgba64le`
     - other values: use cpu decoder. other decoders will fallback to cpu decoder if fail to initialize.
   - `scale`: down scale to a resolution closest to given target resolution. **can significantly improve performance**. usually you can use screen resolution or video renderer resolution. value patterns are
     - widthxheight: set target width and height
     - width: set target width, height = width
     - 1/2, 1/4, 1/8, 1/16: scale to given value
   - `format`: output frame format. can be:
     - `bgr0`: default. bgra with alpha ignored.
     - `bgra`
     - `rgbp16le`: planar rgb, 16bit unsigned channels
     - `rgb48le`: 16bit rgb. `gpu=metal` will output `rgba64le`, otherwise packed 3 channels rgb is not recommended because not supported by gpu renderers except OpenGL.
   - `decompress`:
     - `r3d`: works on all platforms
     - `async`: currently macOS only. faster then `r3d`. `gpu` must be `metal`, `format` must be `rgb48le`.
     - `gpu`: currently macOS only. `gpu` must be `metal`, `format` must be `rgb48le`. lower cpu load, very high gpu load. fps does not increase if scale to a lower resolution than 1/4.

## `BRAW`
Full featured and high performance Blackmagic RAW decoder via [Blackmagic RAW SDK](https://www.blackmagicdesign.com/developer/) **6.0**. You have to enable the [plugin](https://github.com/wang-bin/mdk-braw) via `SetGlobalOption("plugins", "mdk-braw")` before any `Player` is created, and put BlackmacgicRawAPI runtime(from sdk or download from [here](https://sourceforge.net/projects/mdk-sdk/files/deps/braw/)) `BlackmagicRawAPI.dll`(windows x64 / arm64)/`BlackmagicRawAPI.framework`(mac)/`libBlackmagicRawAPI.so`(linux x64) to the location can be loaded. `mdk-braw` plugin must be in the path can be dynamically loaded, for macOS, main bundle's `PlugIns/mdk` and `PlugIns` dir are searched first. To enable multiple plugins, `SetGlobalOption("plugins", "mdk-r3d:mdk-braw")`

Properties:
   - `gpu` or `pipeline`:
     - no, cpu(default). lower fps, higher cpu load.
     - auto: metal > cuda > opencl > cpu
     - metal: metal gpu pipeline. Requires braw runtime component `DecoderMetal`
     - opencl: opencl gpu pipeline. Requires braw runtime component `DecoderOpenCL.dll`(windows) or `libDecoderOpenCL.so`(linux).
     - cuda: cuda gpu pipeline. Requires braw runtime component `DecoderCUDA.dll`(windows) or `libDecoderCUDA.so`(linux).
   - `device`: if there are multiple devices supports a pipeline, a device name can be used to select one
     - nvidia: nvidia gpu. multiple gpu devices support opencl pipeline, select via device name. (nvidia opencl pipeline does not work in my tests)
     - avx2: instruction for cpu pipeline. Requires braw runtime component `InstructionSetServicesAVX2.dll`(windows), `libInstructionSetServicesAVX2.so`(linux) or `InstructionSetServicesAVX2`(mac)
     - sse: instruction for cpu pipeline. full name is `SSE 4.1`.
     - avx: instruction for cpu pipeline. WORST performance! Requires braw runtime component `InstructionSetServicesAVX.dll`(windows) or `libInstructionSetServicesAVX.so`(linux) or `InstructionSetServicesAVX`(mac)
     - other names: will list all devices of the pipeline in the log, then you can choose the substring of one
   - `scale`: down scale to a resolution closest to given target resolution. **can significantly improve performance**. usually you can use screen resolution or video renderer resolution. value patterns are
     - widthxheight: set target width and height
     - width: set target width, height = width
   - `copy`: copy gpu resource to host memory or not
     - 1(default)
     - 0: currently only works for metal and cuda pipeline. opencl pipeline will always in copy mode.
   - `format`: output frame format. can be:
     - `rgba`: default. rgba 8bit
     - `bgra`: bgra
     - `rgb48le`: 16bit rgb. packed 3 channels rgb is not recommended because not supported by gpu renderers except OpenGL.
     - `rgba64le`: 16bit rgba
     - `bgra64le`: 16bit bgra
     - `rgbp16le`: 16bit planar rgb
     - `rgbpf32le`: 32bit planar rgb
     - `bgraf32le`: 32bit packed bgra

Recommended options: `BRAW:gpu=auto:copy=1:scale=ScreenWidthxScreenHeight`

## `nvjp2k`
You have to enable the [plugin](https://github.com/wang-bin/mdk-nvjp2k) via `SetGlobalOption("plugins", "mdk-nvjp2k")` before any `Player` is created, and insert `nvjp2k` before `FFmpeg` in video decoders. Requires [plugin binaries](https://github.com/wang-bin/mdk-nvjp2k/actions) and nvJPEG2000 runtime libraries(and cudart 11.0+).


## `VT`
**RECOMMENDED** for apple platforms. **MDK's own implementation**. Async mode(default) has better performance than `VideoToolbox` decoder in ffmpeg. Support more codecs, for example **VP9 on macOS11+**, **10bit H264, 10bit YUV444 and H264/HEVC GBRP pixel format on M1** and **ProRes**. Support more output formats, 10~16bit yuv 422/444. Properties:
   - `copy`: can be 0(default), 1 and 2.
     - 0: (default) no copy. best performance.
     - 1: lock decoded buffers to be accessible for CPU.
     - 2: lock decoded buffers and copy to host memory. slowest.
   - `async`: can be 1(default) or 0. enable async decoding or not. Decode frame rate in async mode can be 25% higher than `async=0` and ffmpeg `VideoToolbox` decoder.
   - `hardware`: 0, 1(default) or 2. enable hardware decoding(1) or not(0). 2: force hardware decoding, may fail to open decoder if not supported
   - `realTime`: 0 or 1(default)
   - `efficient`: 0 or 1. maximize power efficiency
   - `threads`: number of decoding threads. only supported if `hardware=0` for some decoders
   - `deinterlace`: 0 or 1(default)
   - `width`: desired output width in pixels
   - `height`: desired output height in pixels
   - `format`: decoded frame pixel format. default is the closest supported format(same chroma subsample size) of the optimal output, usually it's a semi-planar format, e.g. `nv12` for 8bit yuv 420, `p010le` for 10bit yuv 420. It also can be packed formats, e.g. uyvy422 for 8bit yuv 422. Some default(optimal?) output formats are not supported in mdk, mdk choose the closest format. for example 10bit yuv422  default output is 'v216', mdk choose 'p210', and choose p416('sv44') instead of 'y416' for yuv444p12 input . Apple silicon may produce 'p420' for 10bit yuv420, and Y planeis r10g10b10a2 alike, mdk choose `p010le` format
   - `fourcc` or `CVPixelFormat`: force the output CVPixelFormat (for testing). To show the complete format list on your device, run `cvformats` in the sdk package.
   - `alpha`: 1(default) or 0, 2 to force 'muxa' codec(not necessary to output alpha). Enable hevc with alpha channel decoding.
   - `scale`: Decode in a lower resolution when possible, the closest supported output size is selected. The value will be applied immediately even when decoding. Supported by prores and prores raw. value can be
        - 1, 1/2, 1/4, 1/8 etc.
        - `${w}x${h}`
   - `verbose`: 0, 1(default) or >1. log decoded frame attachment dictionaries. `1` logs the first frame only; `>1` logs every frame.
   - `print_properties`: print VT Session properties. May crash on macOS 15 with M1 Max and M3 
   - `only`: only these frames, can be "key", "i", "ref", "all". see `drop` property
   - `delivery`: delivery rate, 0.0 ~ 1.0. known to work with jpeg

## `MFT`
**RECOMMENDED** for windows. Win32, UWP hardware and software decoder via Media Foundation. **MDK's own implementation**. Performance is better than D3D11 decoder in ffmpeg. Plugins from microsoft store is required to support VP9, [HEVC](https://www.microsoft.com/en-us/p/hevc-video-extensions-from-device-manufacturer/9n4wgh0z6vhq?irgwc=1&OCID=AID681541_aff_7593_159229&tduid=(ir_wJC0gNTClQca0BAzqwxkEXPhUkjTGXQhW1412Y0)(7593)(159229)()(UUwpUdUnU56397YYwYd)&irclickid=wJC0gNTClQca0BAzqwxkEXPhUkjTGXQhW1412Y0) and [AV1](https://www.microsoft.com/en-us/p/av1-video-extension/9mvzqvxjbq9v). [Source Code](https://github.com/wang-bin/mdk-mft). Properties:
   - `hardware`: hardware implies `async`
       - 0(default) or 1. hardware mft, for example amd mjpeg hardware decoder. 
       - vendor name lower case: nv, nvidia, intel, amd, qcom. select hardware mft decoder match the requrested vendor name
   - `async`: 0(default) or 1. async decoder. may still select sync mft.
   - `activate`: activate index. default is 0. activate list with attributes can be found in the log.
   - `in_type`: input type index. default is -1, i.e. auto selected. input type list with attributes can be found in the log.
   - <del>`out_type`: USE `format` INSTEAD. output type index. default is -1, i.e. auto selected. output type list with attributes can be found in the log.</del>
   - `format`: output format. for example nv12, yuyv422. default is auto selected.
   - `d3d`: can be 0, 9, 11, 12.
     - 0: not using d3d, software decoder.
     - 9: (win32) use d3d9 device, i.e. DXVA2 hardware accelerated.
     - 11: default. (win7+,UWP) use d3d11 device, i.e. d3d11 hardware accelerated.
     - 12: use d3d12 device, hardware accelerated. 0-copy is supported by the d3d12 renderer. Since 0.41.0, CPU mapping is available as a fallback if native rendering fails. **Lowest memory load**, about 1/4 lower than MFT:d3d=11, also lower than FFmpeg d3d11va and d3d12va.
   - `fallback`:
     - 1: default. fallback to lower d3d version if specified version is unsupported. will not fallback to `d3d=0`
     - 0: returns error if failed to use given d3d version
   - `pool`: 
     - 0: default for audio(required by dolby audio decoder?). allocate memory for every decoded sample if necessary.
     - 1: default for video. use a pool for decoded samples to reduce memory allocation and copy.
   - `copy`: can be 0, 1, 2.
     - 0: default. for d3d=9/11. No GPU to host memory copy. Best performance
     - 1: map to host memory for d3d=9/11, or copy to host memory for d3d=0
     - 2: map and copy to host memory
   - `feature_level`: d3d11 device feature level to create. from "9.1" to "12.1"(default)
   - `vendor`: d3d11 device vendor name. can be intel, amd, nvidia, qualcom, microsoft
   - `adapter`: d3d9/11 adapter number. default 0. Used to select GPU for decoding. -1 to select by system
   - `low_latency`: low latency mode. can be 0(default) and 1. decoded frames can be out of order for some videos with b-frames if low latency is enabled.
   - `ignore_profile`: ignore h264 profile. default 0.
   - `ignore_level`: default 1. doc says max h264 level is 5.1, but actually higher level is also supported.
   - `kmt`: 0(default) or 1. resource sharing via keyed mutex in multiple command queues(decode + render device context). BUG: failed to decode. If decoder and renderer use the same device context, kmt is not required.
   - `shared`: 0 or 1(default). resource sharing via legacy mechanism. for d3d=11 win8+.
   - `shader_resource`: 0(default) or 1. d3d=11 and win8+ only. Set 1 to let decoder output textures can be sampled by shader directly to support 0-copy(no gpu copy) rendering and get best performance, but may result in decode error for some GPUs, see https://github.com/wang-bin/mdk-sdk/discussions/173
   - `blacklist`: codec blacklist because of poor support. string, "codec1codec2..." or "codec1+codec2+...", default is "mpeg4".
   - `debug`: 0(default) or 1. enable d3d11 debug layer
   - `buffers`: minimum output sample count (`MF_SA_MINIMUM_OUTPUT_SAMPLE_COUNT`). default 0 (unset). positive values request a larger D3D texture array / sample pool; actual `ArraySize` is GPU/stream dependent (e.g. AMD may add overhead or ignore small values; some NVIDIA HEVC/DV paths stay at 1).
   - `progressive_buffers`: minimum progressive output sample count (`MF_SA_MINIMUM_OUTPUT_SAMPLE_COUNT_PROGRESSIVE`). default is the same as `buffers`. set both when you need them independently.
   - `verbose`: 0(default when opening), 1 or >1. dump output sample attributes (and related D3D texture array size). `1` logs the first output only; `>1` logs every output.

Recommended options: `MFT:d3d=11`

## `AMediaCodec`
**RECOMMENDED** for android. Android hardware decoder. **MDK's own implementation**. Support both [NDK(default if available) and java implementation](https://github.com/wang-bin/AND). Supports async mode. . Properties:
   - `java`: can be 0(default) or 1. Use java or NDK api. DO NOT set both 0 and 1 for multiple decoders at the same time
     - 0: prefer NDK C API if available. the default and recommended. ndk api is available since android 5.0(api level 21).
     - 1: always use java API. NOT RECOMMENDED.
   - `tunnel`: 0(default) or 1. tunneled playback. also requires `window` to be an  ANativeWindow ptr. 
   - `surface`:
     - 0: decode to host memory(ByteBuffer) with `image=0`. Slower.
     - 1: default. decode to a surface provided by SurfaceTexture, AImage or user. Better performance.
     - jni surface ptr(jobject): decode to provided surface, usually from a SurfaceView, video tunnel mode. Usually you have to use the return value of `NewGlobalRef()`. When surface changes, call `setDecoders(mdk::MediaType::Video, {"AMediaCodec:dv=1:image=0:surface=" + std::to_string((intptr_t)player->surface)})`.
   - `window`: ANativeWindow ptr value, decode to provided ANativeWindow, video tunnel mode. Usage is similar to decoding to surface.
   - `image`:
     - 0: use SurfaceTexture or user provided Surface/ANativeWindow
     - 1(default): use AImageReader to provide Surface/ANativeWindow when available (Android API 26+). Required for Vulkan 0-copy rendering.
   - `images`: maximum number of acquired images held by AImageReader, default 32.
   - `acquire`: when using AImageReader
     - `latest`: default, acquire the latest image asynchronously.
     - `next`: acquire the next image.
     - `next_async` or `next_sync`: explicitly select asynchronous or synchronous sequential acquisition.
   - `reuse`: reuse egl image
   - `glcontext`: 0(default) or 1. create a glcontext when creating SurfaceTexture w/o a valid current context
   - `lazy_tex`: 0 or 1(default). delay texture creation when creating SurfaceTexture w/o a valid current context
   - `attach_once`: 0 or 1(default). attach to gl context only once
   - `copy`: can be 0(default) or 1
     - 0: no copy. faster
     - 1: copy from decoded ByteBuffer. Overrides Surface output.
   - `format`: request a 10-bit ByteBuffer output format, e.g. `AMediaCodec:surface=0:image=0:format=p010le` (API 33+) or `p210le` (API 36+), subject to codec support.
   - `async`: can be 0 or 1(default).
     - 0: sync mode
     - 1: async mode if available. API 28(android P) and `java=0` is required.
   - `dv`: use dolby vision decoder for dolby vision videos. can be 0, 1(default) or -1. 
     - 0: do not use dolby vision decoder
     - 1: use dolby vision decoder for profiles not backward compatible if necessary
     - -1: always use dolby vision decoder to process color
   - `name`: force a codec name, e.g. `c2.dolby.decoder.hevc`. only for testing
   - `mime`: 1 or 0(default), create codec by mime type or not.
## `OH`
ohos hardware decoder. Properties:
- `name`: specify codec name. otherwise find codec by mime type.
- `mime`: 0(default) or 1, create decoder by mime type or not.
- `copy`: 0(default) or 1
   - `0`: decode to surface, or direct upload decoded buffer
   - `1`: decode to buffer and copy out
- `sw`: 
   - `0`: hardware only
   - `1`: software only
   - `-1`: prefer hardware, fallback to software
- `low_latency`: 0 or 1
- `surface`: 0, 1(default) or surface id. decode to internally created `OHNativeWindow*`, or user provided surface id.
- `window`: 0(default) or `OHNativeWindow*`, decode to user provided `OHNativeWindow*` or not
- `nativebuffer`: 0 or 1(default, implies `surface=1`), use `OH_NativeBuffer` for 0-copy OpenGL ES or Vulkan rendering (subject to driver support). Supports YUV sampling.
- `acquire`: `latest` (default on API 22+) or `next`. On older versions buffers are acquired in sequence.

## `CUDA`
Win32 and linux hardware decoder for NVIDIA GPUs. **MDK's own implementation**. Properties:
   - `device` or `hwdevice`: 0(default) or N.
   - `stream`: 0 or 1(default). 1 to use stream.
   - `pbo`: 0(default) or 1, import cuda data into OpenGL PBOs instead of textures.
   - `array`: array size of array texture, d3d11 only. 0 or 1: not array.
   - `persistent`: 0(default) or 1. persistent mapping gl/dx11 resource to cuda
   - `copy`: 0(default) or 1. copy to host memory or not. 0 is faster.
   - `deinterlace`: deinterlace algorithm. can be `bob`, `weave`, `adaptive`
   - `surfaces`: (default=20) number of decoder surfaces
   - `maxdelay`: (default=4) Max display queue delay. recommend is 2~4
   - `lock`: (default=0) use cuvid lock or not
   - `padding`: 0(default) or 1. Output has padding data.(test only)
   - `map`: (default 8) Maximum number of output surfaces simultaneously mapped.
   - `extMem.dedicated`: 0(default) or 1, d3d12 external memory dedicated allocation
   - `primaryCtx`: 0 or 1(default). prefer primary context instead of creating a new context

same as global options `cuda.device`, `cuda.hwdevice`, `cuda.stream`, `cuda.pbo`, `cuda.array`, `cuda.persistent`


## `VAAPI`
or `vaapi`. Hardware decoder widely used on linux(from ffmpeg). [Also supported on windows](https://devblogs.microsoft.com/directx/video-acceleration-api-va-api-now-available-on-windows). Properties:
- `copy`: 0(default) or 1
- `threads`: number of decoding threads. 0: logical cpu cores+1
- `hwdevice`: drm fd device path, or `XOpenDisplay()` parameter
- `display`: va display type, can be `x11`(default), `drm`
- `shared`: 0 or 1(default). shared VADisplay. seems vaTerminate must be in the same thread as vaInitialize, otherwise may result in crash or memory leak. use shared display can avoid vaTerminate.
- `x11`, `Display`, `Display`, `Display*`, `X11Display`: x11 display ptr value as a string.
- `wl_display`, `wl_display*`: wayland display ptr value as a string.
- `drm`: drm device path
- `device`: drm device path on linux(same as `drm`). adapter index or vendor name(case insensitive substring) on windows, e.g. `device=nv` or `device=amd`.
- `vendor`: drm vendor name(case insensitive substring), can be a substring of full vendor name, e.g. can be "nv", "intel", "amd" etc.
- `DRMFd`: address of drm fd
- `interop`: interop method for 0-copy rendering. can be `x11`, `drm`, `drm2`, `dri3`, the value is auto selected depending on current opengl context type, GLX or EGL, you can also explicitly set a value. legacy `drm` may not work on new drivers. 
    - `x11`: default for GLX. glx texture or egl image from pixmap. requires libva-x11. may not work for some drivers/hardwares, e.g. [intel iHD/i965 new drivers may not support vaPutSurface](https://github.com/intel/libva/issues/677), and `eglCreateImageKHR` may fail, then will fallback to `dri3` interop. Supports `external=1` property. You can use environment variables `export LIBVA_DRI3_DISABLE=1` to use dri2 then may work.
    - `dri3`: glx texture or egl image from x11 dri3 pixmap from drm exported from libva. [dri3 is used since libva2.17 and may break va-x11](https://github.com/intel/libva/issues/677), then dri3 interop is the only option for GLX. also can be used by EGL. requires `VAEntrypointVideoProc`(`vainfo -a`). for intel you may need to install `intel-media-va-driver-non-free`, other drivers(opensource iHD and i965) may not support VideoProc. Tested on intel, amd gpus. `dri3` may be more efficient than `x11` interop(no blit). Supports `external=1` property.
    - `drm`: legacy drm prime api from libva-drm
    - `drm2`: default for EGL. drm prime 2 api from libva-drm. will fallback to `drm` if `drm2` is not supported.
- `composed`: 0(default) or 1, for DRM PRIME 2 export (OpenGL drm2 and Vulkan interop).
    - 1: export a composed multi-planes yuv layer, layer format is a multi-planes format, e.g. NV12 input will export an NV12 layer
    - 0: export multi layers, 1 layer per plane, layer format is plane format. for example NV12 input will output 2 layers: R + RG
- `external`: 0(default) or 1(auto detect). same as [global option](https://github.com/wang-bin/mdk-sdk/wiki/Global-Options) `eglimage.external`. It's auto enabled when required(external only formats, e.g. RaspberryPi OS hevc hardware decoder, rockchip 10bit formats, mjpeg YUYV output, all NVIDIA outputs). Can also be tested on `VAAPI` and `VADRM` decoder.
    - 1: sample as an external (rgb) texture. **OpenGLES** is required. Use drm prime or x11/dri3 pixmap as an rgb texture in renderer.
    - 0: sample as 2D textures. for both OpenGL and ES2+
- `storage`/`immutable`: 0, 1 or -1. same as [global option](https://github.com/wang-bin/mdk-sdk/wiki/Global-Options) `eglimage.storage`
    - 0: use `GL_OES_EGL_image` extension. Spec says it requires OpenGL ES, but in fact desktop OpenGL usually support this extension.
    - 1: use use immutable texture storage via `GL_EXT_EGL_image_storage` extension, supports desktop OpenGL and ES3. May failed for yuv plane formats(nvidia) and then rgb format will be used. can be combine with `external`.
    - -1: try to use immutable texture storage only if `GL_OES_EGL_image` not supported.
- `vpp`: 0(default), 1(RGBX), or `VA_FOURCC_*` as fourcc string(e.g. "NV12", "RGBX"). force vaapi vpp to convert to a new format
 
For drm/drm2 interop, all `display`, `interop`, `composed` and `external` combinations are supported.


|display\interop|x11, dri3 pixmap|  legacy drm   |   drm2   |
|---------------|---------------|----------------|----------|
|  x11          |    EGL/GLX    |       EGL      |    EGL   |
|  drm          |               |       EGL      |    EGL   |


For X11 OpenGL interop, you **MUST** call `SetGlobalOption("X11Display", DisplayPtr)`. For external Wayland windows, set `SetGlobalOption("wl_display*", disp)` using the display that owns the window. [Qt example](https://github.com/wang-bin/mdk-examples/blob/632aff39d485b26af4f70646395c48a6ca8a0505/Qt/qmlrhi/VideoTextureItem.cpp#L22). You also have to ensure `XInitThreads()` is called before any X11 call (Qt and GLFW already do).

same as global options `vaapi.composed`, `vaapi.vpp`, `vaapi.display`, `vaapi.interop`, `vaapi.device`

### Drivers
#### Intel
You may have to set environment var `LIBVA_DRIVER_NAME` if the default does not work. For example `export LIBVA_DRIVER_NAME=i965` for intel

#### Nvidia
https://github.com/elFarto/nvidia-vaapi-driver

To use nv gpu on dual-GPU system, you can use switcherooctl to select nv gpu, then no need to set `LIBVA_DRIVER_NAME`. For OpenGL 0-copy rendering, EGL is also required

```bash
export LIBVA_DRIVER_NAME=nvidia
switcherootctl list  # show gpus, select nvidia(assume 1 here)
switcherootctl launch -g 1 ./glfwplay -platform wayland -c:v VAAPI:display=drm -es test.mp4
switcherootctl launch -g 1 ./glfwplay -platform x11 -c:v VAAPI -es test.mp4

```

## `VADRM`
Almost the same as `VAAPI` except the output is DRM PRIME instead of a VAAPI surface. Since 0.41.0, Vulkan supports 0-copy rendering of both VAAPI and VADRM frames via DMA-BUF on supported devices. VAAPI also recognizes NVIDIA Q416 (YUV444P16LE) surfaces. See [Zero Copy Renderer](https://github.com/wang-bin/mdk-sdk/wiki/Zero-Copy-Renderer#vulkan).

## `VDPAU`
or `vdpau`. Linux hardware decoder for NVIDIA GPUs(from ffmpeg). Properties:
- `copy`: 0(default) or 1
- `threads`: number of decoding threads. 0: logical cpu cores+1
- `hwdevice`: `XOpenDisplay()` parameter
- `interop`: force an interop method, can be
    - `video`: map `VdpVideoSurface` as yuv textures. **default** for nvidia gpus
    - `output`: map `VdpOutputSurface` as an rgb texture. **default** for non-nvidia gpus
    - `pixmap`: render to an x11 pixmap and use as an rgb texture. support any combination of EGL+OpenGLES and GLX+OpenGL/OpenGLES. But seems broken in my recent test on some devices.
- `connection_type`: can be "drm" or "x11". NOT IMPLEMENTED
- `kernel_driver`: NOT IMPLEMENTED
- `driver`: NOT IMPLEMENTED

same as global options `vdpau.interop`

You may have to set environment var `VDPAU_DRIVER` if the default does not work. For example `export VDPAU_DRIVER=radeonsi` for amd.

To use nv gpu on dual-GPU system, you can use switcherooctl, for example for glfwplay

```
export VDPAU_DRIVER=nvidia # usually it's the default
switcherooctl launch -g 1 ./glfwplay -platform x11 -c:v vdpau test.mp4
```

You **MUST** call `SetGlobalOption("X11Display", DisplayPtr)` to enable 0-copy rendering, otherwise **may** fail. [Qt example](https://github.com/wang-bin/mdk-examples/blob/632aff39d485b26af4f70646395c48a6ca8a0505/Qt/qmlrhi/VideoTextureItem.cpp#L22). You also have to ensure `XInitThread()` is called before any x11 call(Qt already does).


## `rockchip`
requires libmdk-rockchip.so(auto copied if using cmake). supports h264/5, vp8/9, av1, mjpeg, avs1, avs+, avs2 etc.

properties:
- `buffer`: buffer type
    - `drm`: default
    - `ion`:
    - `dma_heap`:
- `flags`: buffer flags "flag1+flag2", "flag1" or "+flag1" etc.
    - `cachable`:
    - `secure`:
    - `cma`:
    - `dma32`:
    - `wc`:
    - `kmap`:
- `bufs`: max buffer count. default 16
- `deinterlace`: default 0
- `afbc`: enable AFBC or not
  - 0: output NV12 for 8 bit and NV15 for 10 bit
  - 1: output `'YU08'` for 8 bit and `YU10` for 10 bit

## `rkmpp`
same as `FFmpeg:hwaccel=rkmpp:hwcontext=drm`. For RockChip. Tested with upstream ffmpeg and [ffmpeg-rockchip](https://github.com/nyanmisaka/ffmpeg-rockchip)

properties:
- afbc: enable AFBC or not
  - 0: output NV12 for 8 bit and NV15 for 10 bit
  - 1: output `'YU08'` for 8 bit and `YU10` for 10 bit
  - rga: output NV12 for 8 bit and NV15 for 10 bit


## `MMAL`
Raspberry pi hardware decoder(from ffmpeg). Properties:
 - `copy`: 0(default) or 1
 - `threads`: number of decoding threads. 0: logical cpu cores+1

## `mmal`
Raspberry pi hardware decoder. **MDK's own implementation**. Properties:
   - `copy`: 0(default), 1 or 2.
     - 0: decoded frame can be rendered without copy. Best performance
     - 1: decode into host memory.
     - 2: decode into host memory and copy. slowest.
   - `format`: decoded pixel format name. Seems only `yuv420p` works.
   - `extra_in`: (default 10) extra input buffers
   - `extra_out`: (default 0) extra output buffers

## `CedarX`
Sunxi hardware decoder. **MDK's own implementation**. Can be rendered via arm UMP acceleration.

## `V4L2M2M`
From ffmpeg. alias of `FFmpeg:hwaccel=v4l2m2m`. RaspberryPi OS system ffmpeg supports drm_prime frame output, you can use it to get maximum performance.

## `dav1d`
software av1 decoder via dav1d, requires dav1d runtime library, e.g. libdav1d.5.dylib for apple, libdav1d.so.5 for linux, libdav1d.dll(download from https://code.videolan.org/videolan/dav1d/-/pipelines) for windows and libdav1d.so for android. Will automatically fallback to dav1d decoder if `Player.setDecoders()` is not called and dav1d library is found. Properties:
- `threads`: default 0(logical cores)
- `tile_threads`: tile threads. default is 0(`sqrt(threads)`)
- `frame_threads`: frame threads. default is 0(`threads/tile_threads`)

_NOTE_: if `setDecoders(MediaType::Video,...)` is not called, `dav1d` will be automatically used when necessary, otherwise you have to explicitly add `dav1d` in decoder list `setDecoders(MediaType::Video, {..., "dav1d", ...})`

## `hap`
[Hap](https://hap.video) is decoded as compressed textures, and uncompressed on GPU. Lower cpu, gpu and memory load compared with ffmpeg hap decoder. Only desktop platforms are supported, including windows, uwp, macOs and linux. Supported codecs are `Hap1`, `Hap5`, `HapY` and `HapM`.

_NOTE_: if `setDecoders(MediaType::Video,...)` is not called, `hap` will be automatically used when necessary, otherwise you have to explicitly add `hap` in decoder list `setDecoders(MediaType::Video, {..., "hap", ...})`. `FFmpeg` based hardware decoders may fallback to ffmpeg hap decoder, so you **MUST** insert `hap` before those decoders


## D3D12
or `d3d12va`. Win32, UWP hardware decoder(from ffmpeg). Since 0.41.0, supports FFmpeg 8.1+ frame layout changes and on-demand CPU download if native rendering fails with copy=0. Properties:
- `copy`: 0(default) or 1
- `threads`: number of decoding threads. 0: logical cpu cores+1
- `hwdevice`: dxgi adapter index
- `debug`: debug layer

## D3D11
or `d3d11va`. Win32, UWP hardware decoder(from ffmpeg). Properties:
- `copy`: 0(default) or 1
- `threads`: number of decoding threads. 0: logical cpu cores+1
- `hwdevice`: dxgi adapter index
- `debug`: debug layer
- `shader_resource`: 0(default) or 1. Set 1 to let decoder output textures can be sampled by shader directly to support 0-copy(no gpu copy) rendering and get best performance, but may result in decode error for some GPUs, see https://github.com/wang-bin/mdk-sdk/discussions/173
- `kmt`: 0(default) or 1. resource sharing via keyed mutex in multiple command queues(decode + render device context). BUG: failed to decode.
- `nthandle`: 0(default) or 1. share with nt handle.

## DXVA
or `dxva2`. Win32 hardware decoder(from ffmpeg). Properties:
- `copy`: 0(default) or 1
- `threads`: number of decoding threads. 0: logical cpu cores+1
- `hwdevice`: d3d9 adapter index

## `QSV`
or `qsv`. Intel QuickSync (tested on windows) (from ffmpeg). Properties:
- `copy`: 0(default) or 1
- `d3d`: 11(default) or 9. requires ffmpeg5.0+. output d3d11 or d3d9.
- `threads`: number of decoding threads. 0: logical cpu cores+1
- `hwdevice `: implementation. can be "auto", "sw", "hw", "auto_any", "hw_any", "hw2", "hw3", "hw4"

## NVDEC
or nvdec. Win32 and linux hardware decoder for NVIDIA GPUs(from ffmpeg). Properties:
- `copy`: 0(default) or 1
- `threads`: number of decoding threads. 0: logical cpu cores+1
- `hwdevice`: cuda device index

## VideoToolbox
or `videotoolbox`. macOS and iOS hardware decoder(from ffmpeg).
    
- `format`: software pixel format. can be "bgra", "nv12", "p010le", "yuv420p", "uyvy422" etc.

## MediaCodec
or `mediacodec`. Android hardware decoder(from ffmpeg) Properties:
- `copy`: 0(default) or 1
- `threads`: number of decoding threads. 0: logical cpu cores+1
- `surface`:
    - 0: decode to host memory(ByteBuffer). slower
    - 1: default. decode to a surface provided by SurfaceTexture, AImage or user. Better performance.
    - jni surface ptr(jobject): decode to provided surface, video tunnel mode. Usually you have to use the return value of `NewGlobalRef()` 
- `window`: ANativeWindow ptr value, decode to provided ANativeWindow, video tunnel mode.
- `image`:
    - 0: use SurfaceTexture or user provided surface
    - 1(default where available): use AImageReader to provide Surface (Android API 26+). Required for Vulkan 0-copy rendering.
- `images`: maximum number of acquired images held by AImageReader, default 32.
- `acquire`: when using AImageReader
    - `latest`: default. acquire the latest image.
    - `next`: acquire the next image.


# Audio Decoders
Decoders are selected by [`Player.setDecoders(MediaType::Audio, ...)`](https://github.com/wang-bin/mdk-sdk/wiki/Player-APIs#void-setdecodersmediatype-type-const-stdvectorstdstring-names), or `-c:a names` option for examples(glfwplay, mdkplay etc.)

Available builtin decoder names and properties are:

## `FFmpeg`


## `MFT`


## `AMediaCodec`

## `OH`

# Comparisions

## MFT and FFmpeg D3D Decoders
- MFT supports more codecs
- FFmpeg d3d12 may fail to decode, MFT:d3d=12 works
- MFT may use software fallback if not supported, e.g. radeon r7 430 does not support hevc(how to control?)
