|       Name       | Type  | Default | Range |        Description             |
|------------------|-------|---------|-------|--------------------------------|
|      MDK_LOG     |  int  |    0    |  0/1  | print log or not               |
|  MDK_LOG_STATUS  |  int  |    1    |  0/1  | print playback progress or not |
|      VO_DROP     | float |    0    | [0,1] | frame drop rate on video output|
|ALSA_DEVICE       | int   |         |  0/1  | alsa device name               |
|CUDA_DEVICE       | int   |         | >0    | cuda device index              |
|CUDA_STREAM       | int   |    1    |  0/1  | use cuda stream or not         |
|CUDA_PBO          | int   |    0    |  0/1  | use pbo to interop cuda with gl|
|MMAL_EGLIMAGE_POOL| int   |    0    |  >0   | use eglimage pool for mmal rendering |
|GL_MMAL_FORMAT    | string|         |rgba,yuv420p| pixel format of converted eglimage from mmal buffer|
|VAIMAGE_DERIVE    | int   |    1    |  0/1  | use vaapi derived image if map to host memory |
|VAIMAGE_FORMAT    | string|         |       | select a pixel format to get vaapi surface data. derived image is disabled |
| GL_VAAPI         | string|         |x11/drm/drm2| how to convert vaapi surface to gl texture |
| GL_VDPAU         | string|         |video/output/pixmap| how to convert vdpau surface to gl texture |
| GL_MAJOR         |  int  |         | [2,4] | major version of opengl context to create |
| GL_MINOR         |  int  |         | [0,6] | minor version of opengl context to create |
| GL_PROFILE       | string|         |core/compat/no| profile of opengl context to create |
| GL_ES            |  int  |         |  0/1  | create OpenGL Desktop or ES  |
| GL_EGL           |  int  |         |  1/0  | prefer EGL or not |
| EGL_LIB          | string|         |       | force libEGL path |

