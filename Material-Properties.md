## General

Material property files define the material properties and textures. ~~For numbered-range textures (ie: Optifine CTM), a single PBR properties file can be defined using the `range.min` and `range.max` values.~~

**wrap-x** = `true` | `false`  
Determines how texture coordinates are wrapped when applying image filters. The default value is `true`.

**wrap-y** = `true` | `false`  
Determines how texture coordinates are wrapped when applying image filters. The default value is `true`.

**input.format** = `<type>`  
Specifies the encoding format to use for reading source textures. See [[Material Formats]] for more information.

**resize.enabled** = `true` | `false`  
Specifies whether the current texture can be automatically resized on publish. The default value is `true`.

**range.min** = `<number>`  
The minimum index of the numbered texture range. Requires 'range.max' to also be set.

**range.max** = `<number>`  
The maximum index of the numbered texture range. Requires 'range.min' to also be set.

## Material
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
