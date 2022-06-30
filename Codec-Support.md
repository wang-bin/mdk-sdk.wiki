|    Decoder\Codec   |    AV1     |     VP9       |     HEVC    |      H264      | ProRes  |   VP8   |  VC1  |  MPEG4 | MPEG2 | MJPEG |
|--------------------|------------|---------------|-------------|----------------|---------|---------|--------|-------|-------|-------|
|   VT               |            |   Y(macOS11)  | Y(+gbrp<sup>[1]</sup> M1+alpha<sup>[2]</sup>+gray<sup>[3]</sup>) |Y(420/422 10bit<sup>[0]</sup>+gbrp<sup>[1]</sup> M1+gray<sup>[3]</sup>)|   Y     |         |        |       |   Y   |   Y   |
|VideoToolbox(FFmpeg)|            | Y(macOS11)<sup>[4]</sup> |      Y      |        Y<sup>[4]</sup>       |    Y    |         |        |   Y   |   Y   |       |
|   MFT              |Y(extension, 8k 10bit)|     Y         | Y(extension, P012/420p12bit<sup>[5]</sup>)|        Y       |         |    Y    |    Y   |       |   Y   |   ?   |
|   D3D11            |     Y      |     Y         |      Y      |        Y       |         |         |    Y   |       |   Y   |       |
|   DXVA             |     Y      |     Y         |      Y      |        Y       |         |         |    Y   |       |   Y   |       |
|   CUDA             | Y(8k 10bit)|  Y(420p12)  |Y(420p12,444p10/12<sup>[5]</sup>)|    Y(10bit)    |         |         |    Y   |   Y   |   Y   |   Y   |
|   NVDEC(FFmpeg)    |  Y(buggy)  |  Y(420p12)  |Y(420p12,444p10/12<sup>[5]</sup>)|    Y(10bit)    |         |         |    Y   |   Y   |   Y   |   Y   |
|   CUVID(FFmpeg)    |  Y(buggy)  |  Y(420p12)  |Y(420p12,444p10/12<sup>[5]</sup>)|    Y(10bit)    |         |         |    Y   |   Y   |   Y   |   Y   |
| AMediaCodec        |     Y      |     Y         |      Y      |        Y       |         |    Y    |        |   Y   |   Y   |       |
| MediaCodec(FFmpeg) |     Y      |     Y         |      Y      |        Y       |         |    Y    |        |   Y   |   Y   |       |
|  VAAPI(FFmpeg)     |     Y      |     Y         |      Y      |        Y       |         |    Y    |    Y   |   Y   |   Y   |   Y   |
|  VDPAU(FFmpeg)     |            |     Y         |      Y      |        Y       |         |    Y    |    Y   |   Y   |   Y   |   Y   |
| V4L2M2M(FFmpeg)    |            |     Y         |      Y      |        Y       |         |    Y    |    Y   |   Y   |   Y   |       |
|   mmal             |            |               |             |    Y(10bit)    |         |    Y    |    Y   |   Y   |   Y   |   Y   |
|   MMAL(FFmpeg)     |            |               |             |    Y(10bit)    |         |    Y    |    Y   |   Y   |   Y   |   Y   |
|   CedarX           |            |               |             |        Y       |         |    Y    |    Y   |   Y   |   Y   |   Y   |
|   QSV(FFmpeg)      |            |               |             |        Y       |         |         |        |       |       |   Y   |
|   hap              |            |               |             |                |         |         |        |       |       |       |

- [0] confirmed on M1
- [1] planar RGB format
- [2] manually enable hevc alpha channel decoding via `VT` property `alpha=1`
- [3] 8~16 bit gray
- [4] ffmpeg 5.0 is required
- [5] gtx1000 for 420p 12bit? rtx2000 for 444p 8/10/12 bit
