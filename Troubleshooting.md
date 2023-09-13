## Mosaic and high latency in rtsp
Use FFmpeg decoder if occurs in other decoders. 

Reduce latency:
```
player.setProperty("avformat.fflags", "+nobuffer"); 
player.setProperty("avformat.analyzeduration", "10000"); 
player.setProperty("avformat.probesize", "1000"); 
player.setProperty("avformat.fpsprobesize", "0"); 
player.setProperty("avformat.avioflags", "direct"); 
```
use tcp
```
player.setProperty("avformat.rtsp_transport", "tcp");
```
You can also set the options globally without changing url `SetGlobalOption("avformat", "fflags=+nobuffer:analyzeduration=10000:probesize=1000:fpsprobesize=0:avioflags=direct")`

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