NOT FINISHED. SEE SDK HEADERS.


### `void setMedia(const char* url, MediaType type)`
Set individual source for **type**, e.g. audio track file. If url is not empty, an individual pipeline will be used for **type** tracks.

If url is empty, use 'type' tracks in MediaType::Video url.

TODO: default type is Unknown


### `const char* url() const`


### `void currentMediaChanged(std::function<void()> cb)`


### `void setNextMedia(const char* url, int64_t startPosition = 0, SeekFlag flags = SeekFlag::FromStart)`
Gapless play the next media after current media playback end.
setState(State::Stopped) only stops current media. Call setNextMedia(nullptr, -1) first to disable next media.
- **startPosition**: start milliseconds of next media
- **flags**: seek flag if `startPosition` > 0

Usually call `currentMediaChanged()` first and `setNextMedia()` is called in the callback, then call `setMedia()`


### `Player& setRenderAPI(RenderAPI* api, void* vo_opaque = nullptr`
see [Render API](https://github.com/wang-bin/mdk-sdk/wiki/Render-API)


### `RenderAPI* renderAPI(void* vo_opaque = nullptr) const`
Get render api. For offscreen rendering, may only api type be valid in `setRenderAPI()`, and other members are filled internally, and used by user after `renderVideo()`


### `void setBufferRange(int64_t minMs, int64_t maxMs, bool drop = false)`

set duration range of buffered data.
- **minMs**: default 4000. wait for buffered duration >= minMs when before popping a packet to decode
- **maxMs**: default 16000. max buffered duration
- **drop**
    - true: drop old non-key frame data to reduce buffered duration until less then maxMs.
    - false: wait for buffered duration less than maxMs before buffering more data

Usually you don't need to call this api. This api can be used for low latency live videos, for example `setBufferRange(0, 1000, true)` will decode as soon as possible when media data received, also it ensures the max delay of rendered video is 1s, and no accumulated delay.


### `int64_t buffered(int64_t* bytes = nullptr) const`
Get buffered undecoded data duration and size.
- **bytes**: buffered bytes
- return: buffered data(packets) duration in milliseconds

### `void setVolume(float value)`
- **value**: >=0. 1.0 is original volume.

### `void setMute(bool value = true)`
mute or not

### `void setBackgroundColor(float r, float g, float b, float a, void* vo_opaque = nullptr)`
Set background color. r, g, b, a range is [0, 1], and default is 0. If out of range, background color will not be filled.


### `void setVideoSurfaceSize(int width, int height, void* vo_opaque = nullptr)`
Window size, surface size or drawable size. Render callback(if exists) will be invoked if width and height > 0.
 
If width or heigh < 0, corresponding video renderer (for vo_opaque) will be removed. But subsequence call with this vo_opaque will create renderer again. So it can be used before destroying the renderer.


### `void setVideoViewport(float x, float y, float w, float h, void* vo_opaque = nullptr)`
The rectangular viewport where the scene will be drawn relative to surface viewport.

x, y, w, h are normalized to [0, 1]


### `void setAspectRatio(float value, void* vo_opaque = nullptr)`
Set video frame display aspect ratio.
- **value**: aspect ratio. can be any, or one of predfined value. If value > 0, frame expend inside viewport. If value < 0, frame expend outside and crop(mdk>0.7.0 or nightly).
    - `IgnoreAspectRatio`: 0, ignore aspect ratio and scale to fit renderer viewport.
    - `KeepAspectRatio`: default, keep frame aspect ratio and scale as large as possible inside renderer viewport.
    - `KeepAspectRatio`: keep frame aspect ratio and scale as small as possible outside renderer viewport.
    - other value > 0: like KeepAspectRatio, but keep given aspect ratio and scale as large as possible inside renderer viewport
    - other value < 0(mdk>0.7.0 or nightly): like KeepAspectRatioCrop, but keep given aspect ratio and scale as small as possible inside renderer viewport


### `void rotate(int degree, void* vo_opaque = nullptr)`
rotate around video frame center
- **degree**: 0, 90, 180, 270, counterclockwise


### `void scale(float x, float y, void* vo_opaque = nullptr)`
scale frame size. x, y can be < 0, means scale and flip.

### `void mapPoint(MapDirection dir, float* x, float* y, float* z = nullptr, void* vo_opaque = nullptr)`
Map a point from one coordinates to another. a frame must be rendered. coordinates is normalized to [0, 1].
- **dir**: value of
```cpp
    enum MapDirection {
        FrameToViewport, // left-hand
        ViewportToFrame, // left-hand
    };
```
- **x, y, z**: points to x/y/z coordinate of viewport or currently rendered video frame. z is not used.




### `setDecoderNames(const std::vector<std::string>& names)`

Try video decoders by name(case sensitive) in the given order and select it if works for current video. This function can be called at anytime. When state is `State::Playing`, new decoders will be applied immediately.


`names` can contain decoder properties. Properties are separated by `:` and in `key=value` pattern. For example, a MFT decoder with d3d11 acceleration is `MFT:d3d=11`, without d3d acceleration and with pool enabled is `MFT:d3d=0:pool=1`.

Decoder name and properties are:

 - `FFmpeg`: All platforms. ffmpeg software decoder. It's the default decoder if no name is specified. Properties(also for ffmpeg based hw decoders):
   - `threads`: number of decoding threads. 0: logical cpu cores+1
   - `codec`: force a codec name
   - `hwaccel`: test only
   - `drop`: 0 or 1(default). control frame drop when seeking.
   - other ffmpeg avcodec properties. for example `lowres=N` for jpeg2000.
 - `VideoToolbox`: macOS and iOS hardware decoder(from ffmpeg).
    - `format`: software pixel format. can be "nv12", "p010le", "yuv420p", "uyvy422" etc.
 - `VT`: macOS and iOS hardware decoder. MDK's own implementation. Async mode(default) has better performance than VideoToolbox decoder in ffmpeg. Properties:
   - `copy`: can be 0(default), 1 and 2.
     - 0: (default) no copy. best performance.
     - 1: lock decoded buffers to be accessible for CPU.
     - 2: lock decoded buffers and copy to host memory. slowest.
   - `async`: can be 1(default) or 0. enable async decoding or not
   - `realTime`: 0 or 1(default)
   - `threads`: number of decoding threads? I forgot my test results.
   - `format`: decoded frame pixel format. can be `nv12`(default and fastest), `p010le`, `rgba`, `uyvy422` and `yuv420p`

 - `MFT`: Win32, UWP hardware and software decoder via Media Foundation. Performance is better than D3D11 decoder in ffmpeg. But may still have bugs. Properties:
   - `d3d`: can be 0, 9, 11.
     - 0: not using d3d, software decoder.
     - 9: (win32) use d3d9 device, i.e. DXVA2 hardware accelerated.
     - 11: (win7+,UWP) use d3d11 device, i.e. d3d11 hardware accelerated.
   - `pool`: can be 0, 1. 1: use a pool for decoded samples to reduce memory copy.
   - `copy`: can be 0, 1, 2.
     - 0: default. for d3d=9/11. No GPU to host memory copy. Best performance
     - 1: map to host memory for d3d=9/11, or copy to host memory for d3d=0
     - 2: map and copy to host memory
   - `feature_level`: d3d11 device feature level to create. from "9.1" to "12.1"(default)
   - `adaptor`: d3d9/11 adaptor number. Used to select GPU for decoding
   - `low_latency`: low latency mode. can be 0(default) and 1. decoded frames can be out of order for some videos with b-frames if low latency is enabled.
   - `ignore_profile`
   - `ignore_level`
 - `D3D11`: Win32, UWP hardware decoder(from ffmpeg).
    - `copy`: 0(default) or 1
    - `threads`: number of decoding threads. 0: logical cpu cores+1
    - `hwdevice`: dxgi adaptor index
    - `debug`: debug layer
    - `share_texture`: 0 or 1(default). set share and srv flags to AVD3D11VAFramesContext so can be shared with renderer
 - `DXVA`: Win32 hardware decoder(from ffmpeg).
    - `copy`: 0(default) or 1
    - `threads`: number of decoding threads. 0: logical cpu cores+1
    - `hwdevice`: d3d9 adaptor index
 - `NVDEC`: Win32 and linux hardware decoder for NVIDIA GPUs(from ffmpeg).
    - `copy`: 0(default) or 1
    - `threads`: number of decoding threads. 0: logical cpu cores+1
    - `hwdevice`: cuda device index
 - `CUDA`: Win32 and linux hardware decoder for NVIDIA GPUs. MDK's own implementation. Properties:
   - `copy`: 0(default) or 1. copy to host memory or not. 0 is faster.
   - `deinterlace`: deinterlace algorithm. can be `bob`, `weave`, `adaptive`
   - `surfaces`: (default=20) number of decoder surfaces
   - `maxdelay`: (default=4) Max display queue delay. recommend is 2~4
   - `lock`: (default=0) use cuvid lock or not
   - `padding`: 0(default) or 1. Output has padding data.(test only)
   - `map`: (default 8) Maximum number of output surfaces simultaneously mapped.
 - `VAAPI`: linux hardware decoder for intel and AMD GPUs(from ffmpeg)
    - `copy`: 0(default) or 1
    - `threads`: number of decoding threads. 0: logical cpu cores+1
    - `hwdevice`: drm fd device path, or `XOpenDisplay()` parameter
 - `VDPAU`: linux hardware decoder for NVIDIA GPUs(from ffmpeg)
    - `copy`: 0(default) or 1
    - `threads`: number of decoding threads. 0: logical cpu cores+1
    - `hwdevice`: `XOpenDisplay()` parameter
    - `connection_type`: can be "drm" or "x11". NOT IMPLEMENTED
    - `kernel_driver`: NOT IMPLEMENTED
    - `driver`: NOT IMPLEMENTED
 - `MediaCodec`: android hardware decoder(from ffmpeg)
    - `copy`: 0(default) or 1
    - `threads`: number of decoding threads. 0: logical cpu cores+1
 - `AMediaCodec`: android hardware decoder. MDK's own implementation. Support both NDK(default if available) and java implementation. Supports async mode. (https://github.com/wang-bin/AND). Properties:
   - `java`: can be 0(default) or 1. Use java or NDK api.
     - 0: prefer NDK C API if available
     - 1: always use java API
   - `surface`: can be 0 or 1(default)
     - 0: decode to host memory(ByteBuffer). slower
     - 1: decode to a surface. Faster.
   - `copy`: can be 0(default) or 1
     - 0: no copy. faster
     - 1: copy from decoded ByteBuffer. Conflicts with `surface=1` and will be ignored
   - `async`: can be 0 or 1(default).
     - 0: sync mode
     - 1: async mode if available. API 28(android P) and `java=0` is required.
 - `MMAL`: raspberry pi hardware decoder(from ffmpeg)
     - `copy`: 0(default) or 1
     - `threads`: number of decoding threads. 0: logical cpu cores+1
- `mmal`: raspberry pi hardware decoder. MDK's own implementation. Properties:
   - `copy`: 0(default), 1 or 2.
     - 0: decoded frame can be rendered without copy. Best performance
     - 1: decode into host memory.
     - 2: decode into host memory and copy. slowest.
   - `format`: decoded pixel format name. Seems only `yuv420p` works.
   - `extra_in`: (default 10) extra input buffers
   - `extra_out`: (default 0) extra output buffers
 - `QSV`: Intel QuickSync (tested on windows) (from ffmpeg). Properties:
    - `copy`: 0(default) or 1
    - `threads`: number of decoding threads. 0: logical cpu cores+1
    - `hwdevice `: implementation. can be "auto", "sw", "hw", "auto_any", "hw_any", "hw2", "hw3", "hw4"
 - `CedarX`: sunxi hardware decoder.
 - `V4L2`: NOT AVAILABLE for now
 - `OMX`: NOT AVAILABLE for now


#### Examples
- Recommended decoders for win32: `player->setVideoDecoders({"MFT:d3d=11", "D3D11", "DXVA", "CUDA", "FFmpeg"});`
- Recommended decoders for linux desktop: `player->setVideoDecoders({"VAAPI", "CUDA", "VDPAU", "FFmpeg"});`
- Recommended decoders for macOS and iOS: `player->setVideoDecoders({"VideoToolbox", "FFmpeg"});`
- Recommended decoders for android: `player->setVideoDecoders({"AMediaCodec", "FFmpeg"});`
- Recommended decoders for raspberry pi: `player->setVideoDecoders({"MMAL", "FFmpeg"});`


### `setAudioDecoders(const std::vector<std::string>& names)`

### `void setTimeout(int64_t ms, std::function<bool(int64_t ms)> cb = nullptr)`
- ms(default 10s): timeout value in milliseconds. Negative is infinit.
- cb: callback to be invoked when time is out
    - return true to abort current operation on timeout
    - A null callback can abort current operation

### `void prepare(int64_t startPosition = 0, PrepareCallback cb = nullptr, SeekFlag flags = SeekFlag::FromStart)`
Preload a media and then becomes `State::Paused`.

To play a media from a given position, call `prepare(ms)` then `setState(State::Playing)`.

- **startPosition** start from position, relative to media start position(i.e. `MediaInfo.start_time`)
- **flags** seek flag if startPosition != 0.

For fast seek(has flag `SeekFlag::Fast`), the first frame is a key frame whose timestamp >= startPosition

For accurate seek(no flag `SeekFlag::Fast`), the first frame is the nearest frame whose timestamp <= startPosition, but the position passed to callback is the key frame position <= startPosition


### `int64_t position() const`
Current playback time in milliseconds. Relative to media's first timestamp. i.e. `mediaInfo().start_time`, which usually is 0.


### `const MediaInfo& mediaInfo() const`
Invalid info if media is not loaded, i.e. `mediaStatus()` has not `MediaStatus::Loaded` flag. You can call it in `prepare()` callback which is called when loaded or load failed.

### `void setState(PlaybackState value)`
request a new state. see https://github.com/wang-bin/mdk-sdk/wiki/Types#enum-state

`setState(State::Stopped)` only stops current media. Call `setNextMedia(nullptr, -1)` before stop to disable next media.

`setState(State::Stopped)` will release all resouces and clear video renderer viewport. While a normal playback end will keep renderer resources and the last video frame. Manually call `setState(State::Stopped)` to clear them.

NOTE: the requested state is not queued. so set one state immediately after another may have no effect.
  e.g. State::Playing after State::Stopped may have no effect if playback have not been stopped and still in Playing state
  so the final state is State::Stopped. Current solution is waitFor(State::Stopped) before setState(State::Playing).
  Usually no waitFor(State::Playing) because we want async load


### `PlaybackState state() const`


### `Player& onStateChanged(std::function<void(State)> cb)`


### `bool waitFor(State value, long timeout = -1)`


### `MediaStatus mediaStatus() const`


### `Player& onMediaStatusChanged(std::function<bool(MediaStatus)> cb, CallbackToken* token = nullptr)`
Add a callback for MediaStatus change.
- **cb**: the callback
- **token**: see https://github.com/wang-bin/mdk-sdk/wiki/Types#callbacktoken


### `void setRenderCallback(std::function<void(void* vo_opaque)> cb)`
Set a callback which is invoked when the vo coresponding to `vo_opaque` needs to update/draw content, e.g. when a new frame is received in the renderer. Also invoked in `setVideoSurfaceSize()`, `setVideoViewport()`, `setAspectRatio()` and `rotate()`.

With vo_opaque, user can know which vo/renderer is rendering, useful for multiple renderers


### `double renderVideo(void* vo_opaque = nullptr)`
Render the next or current(redraw) frame. Foreign render context only (i.e. not created by createSurface()/updateNativeSurface()).

OpenGL: Can be called in multiple foreign contexts for the same vo_opaque.

- **return**: timestamp of rendered frame, or < 0 if no frame is rendered


### `void setPlaybackRate(float value)`
set playback speed. FFmpeg `atempo` filter is required.

- **value**: >= 0.5. 1.0 is original speed


### `float playbackRate() const`


### `void setLoop(int count)`
Set A-B loop repeat count.
- **param**: repeat count. 0 to disable looping and stop when out of range(B)


### `void setRange(int64_t a, int64_t b = INT64_MAX)`
Set A-B loop range, or playback range.
- **a**: loop position begin, in ms.
- **b**: loop position end, in ms. -1, INT64_MAX or numeric_limit<int64_t>::max() indicates b is the end of media


### `Player& onLoop(std::function<void(int)> cb, CallbackToken* token = nullptr)`
Add/Remove a callback which will be invoked right before a new A-B loop.
- **cb**: callback with current loop count elapsed


## `Player& onSync(std::function<double()> cb, int minInterval = 10)`
Set custom sync callback as clock
- **cb**: called when about to render a frame. return expected current playback position(seconds). sync callback clock should handle pause, resume, seek and seek finish events.

### `void snapshot(SnapshotRequest* request, SnapshotCallback cb, void* vo_opaque = nullptr)`
```cpp
using SnapshotCallback = std::function<std::string(SnapshotRequest*, double frameTime)>;
```

Take a snapshot from current renderer. The result is in bgra format, or null on failure. An `MediaEvent` may be fired. see https://github.com/wang-bin/mdk-sdk/wiki/Types#class-mediaevent

When `snapshot()` is called, redraw is scheduled for `vo_opaque`'s renderer, then renderer will take a snapshot in rendering thread. So for a foreign context, if renderer's surface/window/widget is invisible or minimized, snapshot may do nothing because of system or gui toolkit painting optimization.

- **request**: see https://github.com/wang-bin/mdk-sdk/wiki/Types#struct-snapshotrequest
- **cb**: the callback called when video frame is captured, with result request and captured frame time. return a file path to save as file, or empty to do nothing


### `void record(const char* url = nullptr, const char* format = nullptr)`
Start to record or stop recording current media by remuxing packets read. If media is not loaded, recorder will start when playback starts
- **url**: destination. null or the same value as recording one to stop recording
- **format**: forced format if unable to guess from url suffix


### `template<class Frame> Player& onFrame(std::function<int(Frame&, int/*track*/)> cb)`

Set a callback to be invoked before delivering a decoded and avfilter processed(if exists) frame to renderers. Frame can be VideoFrame and AudioFrame(NOT IMPLEMENTED).

The callback can be used as a filter.

- **cb**: callback to be invoked. returns pendding number of frames. callback parameter is input and output frame. if input frame is an invalid frame, output a pendding frame.

For most filters, 1 input frame generates 1 output frame, then return 0.

Example:

```cpp
  player.onFrame<VideoFrame>([&](auto& frame, int){
    // read frame info. or edit the frame and set as output like a filter
    return 0; // usually it's 0, unless you need to output multiple frames
  });
```


### `Player& onEvent(std::function<bool(const MediaEvent&)> cb, CallbackToken* token = nullptr)`
Add/Remove a [MediaEvent](https://github.com/wang-bin/mdk-sdk/wiki/Types#class-mediaevent) listener, or remove listeners.
- **cb**: the callback. return true if event is processed and should stop dispatching.
- **token**: see https://github.com/wang-bin/mdk-sdk/wiki/Types#callbacktoken


### `void setProperty(const std::string& key, const std::string& value)`
Since 0.7.0.
Set additional properties. Can be used to store user data, or change player behavior if the property is defined internally.

  Predefined properties are:
  - "video.avfilter": ffmpeg avfilter filter graph string for video track. take effect immediately when playing(not paused). **ONLY WORKS WITH SOFTWARE DECODERS**
  - "audio.avfilter": ffmpeg avfilter filter graph string for audio track. take effect immediately when playing(not paused).
  - "continue_at_end": do not stop playback when decode and render to end of stream. only setState(State::Stopped) can stop playback

### `std::string property(const std::string& key, const std::string& defaultValue = std::string()) const`

### vo_opaque 参数
用于作为渲染器的id。目前用于外部提供的渲染(OpenGL)上下文。可以为nullptr。调用带有此参数的接口会保证创建了一个相应的渲染器

To support multiple video outputs, mdk uses vo_opaque to identify a video output(maybe rendererId is a better name). vo_opaque is unique for an video output, but it can be any value. For example it's the widget ptr in https://github.com/wang-bin/mdk-examples/blob/master/Qt/QMDKRenderer.cpp#L64 
vo_opaque can be null, which is used when there is only 1 video output. For most programs, 1 output is enough, so null is the default value.