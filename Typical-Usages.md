# Live Recording Playback
If an mpegts/fmp4 file is in recording

`setProperty("continue_at_end", "1")` +  `setActiveTracks(MediaType::Audio, {})`

# Timeline Preview
```
    player.setActiveTracks(MediaType::Audio, {});
    player.setActiveTracks(MediaType::Subtitle, {});
    player.setProperty("continue_at_end", "1"); // TODO: remove
    player.setBufferRange(0);            // w/o buffering
    player.onSync([]{return DBL_MAX;}); // render ASAP
```

# Play Encoded Data While Encoding

create a socket pair, 1 fd is used to write encoded data, another is used for playback
```cpp
player.setMedia("fd:");  // fd protocol only supports "fd:"
player.setProperty("avio.fd", to_string(fd_read)); // ffmpeg url protocol option
```

# Custom IO
It can be built as a plugin. Requres abi headers. Unlike public api headers, Abi headers depends on c++ abi, so requires the same compiler and c++ library as mdk-sdk is built(clang + libc++ for apple, android and linux, msvc/clang-cl + vcrt for windows, no mingw). Steps:
- Download `mdk-abi-sdk` from artifacts of [github actions](https://github.com/wang-bin/mdk-sdk/actions) or [sourceforge](https://sourceforge.net/projects/mdk-sdk/files/nightly/mdk-abi-sdk.7z)
- Extract to existing mdk-sdk folder. A new dir `mdk-sdk/include/abi` is added. 
- Change mdk include path to `mdk_sdk_dir/include/abi` and rebuild the project. You can not mix abi headers and public headers in the same source file. [This is QIODevice example](https://github.com/wang-bin/qtmultimedia-plugins-mdk/blob/qt5/iodevice.h).


# Low Latency Live Stream

Reduce latency:
```
player.setProperty("avformat.fflags", "+nobuffer"); 
player.setProperty("avformat.fpsprobesize", "0"); 
player.setProperty("avformat.analyzeduration", “100000”); 
//player.setProperty("avformat.avioflags", "direct"); 
```

For rtsp, use tcp as transport layer protocol to get stable result

```cpp
player.setProperty("avformat.rtsp_transport", "tcp");
```

To skipping codec probing when it's known

```cpp
player.setProperty("avformat.video_codec_id", "hevc"); // ffmpeg codec name
// same for audio
```

For live streams, we can disable buffering

```cpp
player.setBufferRange(0); // play ASAP.
```

drop outdated data and show the latest frames only(e.g. pause a while and resume, play the latest frames)
```cpp
player.setBufferRange(0, 1000, true); // play ASAP. and keep the latest 1s data
```

By default packets are dropped if until the 1st key-frame packet to ensure correctly initialize decoder, you can disable dropping via
```cpp
player.setBufferRange("reader.starts_with_key", "0");
```

Use FFmpeg decoder if error occurs in other decoders.

For FFmpeg decoder, reducing threads(if using frame threading) can significantly reduce latency(because of frame reordering).
```cpp
player.setProperty("video.decoder", "threads=1");
```
Using slice threading is better if supported by the coded stream(vp8, 9 etc.)
```cpp
player.setProperty("video.decoder", "thread_type=slice");
```

# Transparent Window

## Wayland

Play a video with alpha channel: `./window -surface wayland -c:v vaapi alpha_video.mp4`


