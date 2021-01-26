For PixelGraph to properly mix channel data during publishing, it must know _how_ the source content channels are stored.

# Using the User Interface

<a href="https://github.com/null511/PixelGraph/raw/master/media/wiki/input-properties.png">
<img src="https://github.com/null511/PixelGraph/raw/master/media/wiki/input-properties.png" alt="Input Properties" height="380" />
</a>

- `Format` - Allows a pre-defined texture encoding to be chosen.
- `Texture` - The type of texture storing the channel data.
- `Color` - The color channel of the texture where data is stored.
- `Value-Min` - The minimum value of the _encoding_ channel.
- `Value-Max` - The maximum value of the _encoding_ channel.
- `Range-Min` - The minimum value of the _color_ channel. [0-255]
- `Range-Max` - The maximum value of the _color_ channel. [0-255]
- `Shift` - The amount to shift the value of the _color_ channel.
- `Perceptual` - When enabled, converts the linear value to a perceptual value.
- `Invert` - When enabled, inverts the value of the _encoding_ channel.

# Manual / Command-Line Usage

The content encoding can be manually altered by creating/editing the `input.yml` file in the root of your project. The example below only expands the alpha channel encoding, but the same structure can be applied to all channels.

```yml
format: raw
alpha:
  texture: alpha
  color: alpha
  min-value: 0.0
  max-value: 1.0
  range-min: 0
  range-max: 255
  perceptual: false
  invert: false
diffuse-red: {}
diffuse-green: {}
diffuse-blue: {}
albedo-red: {}
albedo-green: {}
albedo-blue: {}
height: {}
occlusion: {}
normal-x: {}
normal-y: {}
normal-z: {}
specular: {}
smooth: {}
rough: {}
metal: {}
f0: {}
porosity: {}
sss: {}
emissive: {}
```