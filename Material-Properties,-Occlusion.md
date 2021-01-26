The following properties are applied _during publishing_. For information on baking occlusion maps, see [[Generating Occlusion Maps]].

# Using the User Interface

<a href="https://github.com/null511/PixelGraph/raw/master/media/wiki/occlusion-properties.png">
<img src="https://github.com/null511/PixelGraph/raw/master/media/wiki/occlusion-properties.png" alt="Occlusion Properties" height="320" />
</a>

#### Properties
- **Texture** - Allows the file used for the occlusion texture to be manually specified.
- **Value** - Sets a constant value for the occlusion channel when defined.
- **Scale** - Multiplies values of the occlusion channel by the defined value.

# Manual / Command-Line Usage

The following values can be manually specified in the material `pbr.yml` file. For more details on `input`, see [Material Input Properties](Material-Properties,-Input).

```yml
normal:
  input: {}
  texture: <filename>
  value-x: 0.0
  value-y: 0.0
  value-z: 1.0
  scale: 1.0
  noise: 0.0
  curve-x: 0.0
  curve-y: 0.0
```
