`SetGlobalOptions(key, value)`

  - "ffmpeg.loglevel": can be "quiet", "panic", "fatal", "error", "warning", "info", "verbose", "debug", "trace"
  - "avcodec_lib", "avutil_lib", "avformat_lib", "avfilter_lib", "avdevice_lib", "swscale_lib", swresample_lib": path or name of ffmpeg module. See https://github.com/wang-bin/mdk-sdk/wiki/FFmpeg-Runtime#select-ffmpeg-runtime
  - "avcodec", "avutil", "avformat", "avfilter", "avdevice", "swscale", swresample": handle of ffmpeg module type(void*). See https://github.com/wang-bin/mdk-sdk/wiki/FFmpeg-Runtime#select-ffmpeg-runtime
  - "videoout.clear_on_stop": int or bool, default is true. clear renderer if stopped by user