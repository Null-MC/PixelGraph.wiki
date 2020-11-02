MCPBRP allows you to define any custom input or output encoding for PBR materials, but a few common formats have been included to simplify usage. See the [PBR Channel Encoding](PBR-Channel-Encoding) page for more details.

## Default

A "raw" encoding that stores all material channels as separate files.
- Albedo
  + R: `albedo-r`
  + G: `albedo-g`
  + B: `albedo-b`
  + A: `albedo-a`
- Height
  + R: `height`
- Normal
  + R: `normal-x`
  + G: `normal-y`
  + B: `normal-z`
- Occlusion
  + R: `occlusion`
- Smooth
  + R: `smooth`
- Rough
  + R: `rough`
- Metal
  + R: `metal`
- Emissive
  + R: `emissive`

## Lab-1.1

The legacy PBR standard.

- Albedo
  + R: `albedo-r`
  + G: `albedo-g`
  + B: `albedo-b`
  + A: `albedo-a`
- Normal
  + R: `normal-x`
  + G: `normal-y`
  + B: `normal-z`
  + A: `height`
- Specular
  + R: `smooth2`
  + G: `metal`
  + B: `emissive`

## Lab-1.3

The modern PBR standard.

- Albedo
  + R: `albedo-r`
  + G: `albedo-g`
  + B: `albedo-b`
  + A: `albedo-a`
- Normal
  + R: `normal-x`
  + G: `normal-y`
  + B: `occlusion`
  + A: `height`
- Specular
  + R: `smooth2`
  + G: `metal`
  + B: `porosity-sss`
  + A: `emissive-clip`