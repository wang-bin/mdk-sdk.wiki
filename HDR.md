# Tone Mapping
`Player.set(ColorSpaceBT709)`. Supported by all renderers

# HDR10 Metadata Passthrough

`Player.set(ColorSpaceUnknown)` to detect display hdr capability and enabled automatically. `Player.set(ColorSpaceBT2100_PQ)` to force hdr metadata passthrough, SDR images will be tone mapped too.

- [x] Metal: perfectly supported. `MetalRenderAPI.layer` must be provided. [example code](https://github.com/wang-bin/SPV/blob/main/SPV/ViewController.swift#L100)
- [x] D3D11/12: partial supported.
- [ ] Vulkan:
- [ ] OpenGL:


# TODO:
- Dolby Vision