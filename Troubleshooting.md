## Crash on Linux
You may need to install libvdpau1 because libffmpeg.so.4 in sdk depends on it. Or you can delete libffmpeg.so.4 and use system ffmpeg


## Crash in Log Handler
It's a known issue. The reason is unknown. You can `setLogHandler(nullptr)` to disable log completely.

## Mosaic in rtsp
Use FFmpeg decoder if occurs in other decoders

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