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
- [Albedo](PBR-Properties,-Albedo)
- [Height](PBR-Properties,-Height)
- [Normal](PBR-Properties,-Normal)
- [Ambient Occlusion](PBR-Properties,-Ambient-Occlusion)
- [Specular](PBR-Properties,-Specular)
- [Smooth](PBR-Properties,-Smooth)
- [Rough](PBR-Properties,-Rough)
- [Metal](PBR-Properties,-Metal)
- [Porosity](PBR-Properties,-Porosity)
- [Sub-Surface-Scattering](PBR-Properties,-Sub-Surface-Scattering)
- [Emissive](PBR-Properties,-Emissive)
