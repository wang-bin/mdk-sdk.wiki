|Video Decoder\Codec | AV1 | VP9 |Dolby Vision|   HEVC  |    H264    | H263 |ProRes|ProRes RAW|  VP8  | VC1 | MPEG4 | MPEG2 | MJPEG |JPEG2000|HAP|BRAW|R3D|WMV| DV | AVS1/+ | AVS2 |
|--------------------|-----|-----|------------|---------|------------|------|------|----------|-------|-----|-------|-------|------------|--------|---|----|---|---|----|--|--|
|   VT               | Y(not tested)|Y<br>(macOS11)|   |Y<br>(+gbrp<sup>[1]</sup><br>M1+alpha<sup>[2]</sup><br>+gray<sup>[3]</sup>) |Y<br>(420/422 10bit<sup>[0]</sup><br>+gbrp<sup>[1]</sup><br>M1+gray<sup>[3]</sup>) |  Y   |  Y  | Y |   |    | Y |   Y   |   Y   |  |    |  | | | Y | | |
|VideoToolbox(FFmpeg)|     |Y<br>(macOS11)<sup>[4]</sup>| | Y |Y<sup>[4]</sup>|Y| Y |  |  |     |   Y   |   Y    | |  |   |    | | | | | |
| MFT(d3d9, 11, 12)  |Y<br>(extension,<br>8k10bit)| Y | |Y<br>(extension,<br>P012/420p12bit<br><sup>[5]</sup>)| Y |||| Y | Y |Y|Y<br>extension| Y| | | | | Y | Y | | |
|   D3D11            |  Y  |  Y  |         |    Y    |     Y      |       | ||       |  Y  |      |   Y   |      | |   |    | | Y | | | |
|   DXVA             |  Y  |  Y  |         |    Y    |     Y      |       | ||      |  Y  |      |   Y   |       | |   |    | | Y | | | |
|   CUDA             |Y<br>(8k10bit)|Y<br>(420p12)| |Y<br>(420p12,<br>444p10/12<sup>[5]</sup>)|Y<br>(10bit)|| || |Y| Y | Y | Y || |||| | | |
|   NVDEC(FFmpeg)    |Y(buggy)|Y<br>(420p12)| |Y<br>(420p12,<br>444p10/12<sup>[5]</sup>)|Y(10bit)|| || |Y| Y | Y | Y | ||    | || | | |
|   CUVID(FFmpeg)    | Y(buggy) |Y<br>(420p12)|       |Y<br>(420p12,<br>444p10/12<sup>[5]</sup>)|Y(10bit)||| | |Y| Y | Y | Y | ||    | ||| | |
| AMediaCodec        |  Y |  Y  |      Y      |    Y    |      Y     | |       ||    Y    |   |   Y  |   Y   |       |   ||   | ||| | |
| MediaCodec(FFmpeg) |  Y |  Y  |             |   Y    |      Y     | |       ||    Y    |   |   Y  |   Y   |       ||   |    |||| | |
|  VAAPI(FFmpeg)     |  Y |  Y  |             |    Y    |      Y     | Y      | ||    Y    | Y |   Y  |   Y   |   Y   ||   |    |||| | |
|  VDPAU(FFmpeg)     |    |  Y  |             |    Y    |      Y     |        |||    Y    | Y |   Y  |   Y   |   Y   ||   |    |||| | |
| V4L2M2M(FFmpeg)    |    |  Y  |             |    Y    |      Y     |        |||    Y    | Y |   Y  |   Y   |       ||   |    |||| | |
|rkmpp(FFmpeg),rockchip|  Y  |  Y  |             |   Y    | Y(10bit,422)|        |||    Y    |  |   Y  |   Y   |   Y   ||   |    ||||Y|Y|
|   mmal             |    |     |             |         |  Y(10bit)  |        |||    Y    | Y |   Y  |   Y   |   Y   ||   |    ||||| |
|   MMAL(FFmpeg)     |    |     |             |         |  Y(10bit)  |        |||    Y    | Y |   Y  |   Y   |   Y   ||   |    |||| | |
|   CedarX           |    |     |             |         |      Y     |        |||    Y    | Y  |   Y  |   Y   |   Y  ||   |    |||| | |
|   QSV(FFmpeg)      |    |     |             |         |      Y     |        |||         |    |      |       |   Y  ||   |    |||| | |
|   hap              |    |     |             |         |            |        |||         |    |      |       |      || Y |    |||| | |
|   BRAW             |    |     |             |         |            |        |||         |    |      |       |      ||   | Y  |||| | |
|   R3D              |    |     |             |         |            |        |||         |    |      |       |      ||   | | Y ||| | |
|  nvjp2k            |    |     |             |         |            |        |||         |    |      |       |      |Y|  | |  ||| | |
- [0] confirmed on M1
- [1] planar RGB format
- [2] manually enable hevc alpha channel decoding via `VT` property `alpha=1`
- [3] 8~16 bit gray
- [4] ffmpeg 5.0 is required
- [5] gtx1000 for 420p 12bit? rtx2000 for 444p 8/10/12 bit


|Audio Decoder\Codec | Dolby  | DTS | AAC | OPUS | FLAC |MP2/3| AMR |
|--------------------|--------|-----|-----|------|------|-----|-----|
|   MFT              |Y<br>(win8.1+)||  Y |  Y   | Y(?) |  Y  |  Y  |
|  AMediaCodec       |        |     |  Y  |      |      |     |     |


