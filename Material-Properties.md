Material property files are used to group multiple textures, and specify optional properties of the generated material.

### Material Channels
- [Alpha](Material-Properties,-Alpha)
- [Albedo](Material-Properties,-Albedo)
- [Diffuse](Material-Properties,-Diffuse)
- [Height](Material-Properties,-Height)
- [Ambient Occlusion](Material-Properties,-Ambient-Occlusion)
- [Normal](Material-Properties,-Normal)
- [Specular](Material-Properties,-Specular)
- [Smooth](Material-Properties,-Smooth)
- [Rough](Material-Properties,-Rough)
- [Metal](Material-Properties,-Metal)
- [F0](Material-Properties,-F0)
- [Porosity](Material-Properties,-Porosity)
- [Sub-Surface-Scattering](Material-Properties,-Sub-Surface-Scattering)
- [Emissive](Material-Properties,-Emissive)

# Using the User Interface

- **Wrap-X** - Allows texture sampling to wrap horizontally. The default value is `true`.
- **Wrap-Y** - Allows texture sampling to wrap vertically. The default value is `true`.
- **Format** - The texture encoding for the materials textures. See [[Material Formats]] for more information.

# Manual / Command-Line Usage

```yml
wrap-x: true
wrap-y: false
format: <name>
range-min: 0
range-max: 0
```
