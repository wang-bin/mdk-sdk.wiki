# Live Recording Ts
`setProperty("continue_at_end", "1")` +  `setActiveTracks(MediaType::Audio, {})`

# Timeline Preview
```
    player.setActiveTracks(MediaType::Audio, {});
    player.setActiveTracks(MediaType::Subtitle, {});
    player.setProperty("continue_at_end", "1"); // TODO: remove
    player.setBufferRange(0);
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
