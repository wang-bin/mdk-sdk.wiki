## Supported Hardware Decoder and GPU Renderer API Interop

|                    |       OpenGL      |      OpenGL ES    |     D3D11   |
|--------------------|-------------------|-------------------|-------------|
|   VideoToolbox     |        Y          | Y(macOS ANGLE,iOS)|             |
|     QSV(dxva)      |        Y          |     Y             |      Y      |
|  D3D11,MFT:d3d=11  |   Y(wgl ext)      | Y(eglpbuf,stream) |      Y      |
|   DXVA,MFT:d3d=9   |   Y(wgl ext)      |     Y(eglpbuf)    |   Y(dxgi)   |
|      CUDA,NVDEC    |         Y         |     Y(linux)      |      Y      |
|       VAAPI X11    |     Y(pixmap)     |     Y(pixmap)     |             |
|       VAAPI DRM    |                   |     Y             |             |
|       VDPAU        |Y(video,output,x11)|     Y(x11 egl)    |             |
|     MediaCodec     |       ?           | Y(surfacetexture) |             |          
|       MMAL         |                   |     Y             |             |
|      CedarV        |                   |     Y(UMP)        |             |
