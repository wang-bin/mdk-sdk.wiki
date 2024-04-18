## Mosaic and high latency in rtsp
Use FFmpeg decoder if occurs in other decoders. 

Reduce latency:
```
player.setProperty("avformat.fflags", "+nobuffer"); 
player.setProperty("avformat.fpsprobesize", "0"); 
player.setProperty("avformat.avioflags", "direct"); 
```
use tcp
```
player.setProperty("avformat.rtsp_transport", "tcp");
```
You can also set the options globally without changing url `SetGlobalOption("avformat", "fflags=+nobuffer:analyzeduration=10000:probesize=1000:fpsprobesize=0:avioflags=direct")`


## Play Encoded Data While Encoding

create a socket pair, 1 fd is used to write encoded data, another is used for playback
```cpp
player.setMedia("fd:");  // fd protocol only supports "fd:"
player.setProperty("avio.fd", to_string(fd_read)); // ffmpeg url protocol option
```


## Custom IO
It can be built as a plugin. Requres abi headers. Unlike public api headers, Abi headers depends on c++ abi, so requires the same compiler and c++ library as mdk-sdk is built(clang + libc++ for apple, android and linux, msvc/clang-cl + vcrt for windows, no mingw). Steps:
- Download `mdk-abi-sdk` from artifacts of [github actions](https://github.com/wang-bin/mdk-sdk/actions) or [sourceforge](https://sourceforge.net/projects/mdk-sdk/files/nightly/mdk-abi-sdk.7z)
- Extract to existing mdk-sdk folder. A new dir `mdk-sdk/include/abi` is added. 
- Change mdk include path to `mdk_sdk_dir/include/abi` and rebuild the project. You can not mix abi headers and public headers in the same source file. [This is QIODevice example](https://github.com/wang-bin/qtmultimedia-plugins-mdk/blob/qt5/iodevice.h).

## qt quick example render incorrectly on macOS

You may see video is upside down, and lots of qt errors

```
QOpenGLShaderProgram::uniformLocation(qt_Matrix): shader program is not linked
QOpenGLShaderProgram: could not create shader program
QOpenGLShader: could not create shader
QOpenGLShader: could not create shader
shader compilation failed: 
```

It's a qt bug. mdk weak link to X11 libGL.1.dylib(yes, mdk supports GLX on macOS, see https://github.com/wang-bin/mdk-sdk/wiki/OpenGL-Support-Matrix#native-gl-context-to-create-a-client-api), which will be loaded if exists. While qt resolve opengl symbols like this
```cpp

QFunctionPointer QCocoaGLContext::getProcAddress(const char *procName)
{
    return (QFunctionPointer)dlsym(RTLD_DEFAULT, procName);
}
```

So symbols may be resolved from wrong library. Rename your libGL.1.dylib is a workaround for now.