## General

**wrap** = `true` | `false`  
Determines how texture coordinates are wrapped when applying image filters.

**input.format** = `<type>`  
Specifies the encoding format to use for reading source textures. See [[Formats]] for more information.

**resize.enabled** = `true` | `false`  
Specifies whether the current texture can be automatically resized on publish.

**range.min** = `<number>`  
The minimum index of the numbered texture range. Requires 'range.max'

**range.max** = `<number>`  
The maximum index of the numbered texture range. Requires 'range.min'

## Material
- [Albedo](PBR-Properties,-Albedo)
- [Height](PBR-Properties,-Height)
- [Normal](PBR-Properties,-Normal)
- [Occlusion](PBR-Properties,-Occlusion)
- [Specular](PBR-Properties,-Specular)
- [Smooth](PBR-Properties,-Smooth)
- [Rough](PBR-Properties,-Rough)
- [Metal](PBR-Properties,-Metal)
- [Porosity](PBR-Properties,-Porosity)
- [SSS](PBR-Properties,-SSS)
- [Emissive](PBR-Properties,-Emissive)

## Specular

**specular.texture** = `<file>`  
The relative filename to use for the #specular texture.

## Smooth

**smooth.texture** = `<file>`  
The relative filename to use for the #smooth texture.

**smooth.scale** = `value`  
The amount of scaling to apply to the smooth channel of the final texture.

**smooth.value** = `value [0-255]`  
Sets a constant value for the 'smooth' channel.

## Rough

**rough.texture** = `<file>`  
The relative filename to use for the #rough texture.

**rough.scale** = `value`  
The amount of scaling to apply to the rough channel of the final texture.

**rough.value** = `value [0-255]`  
Sets a constant value for the 'rough' channel.

## Metal

**metal.texture** = `<file>`  
The relative filename to use for the #metal texture.

**metal.value** = `value [0-255]`  
Sets a constant value for the 'metal' channel.

## Occlusion

**occlusion.texture** = `<file>`  
The relative filename to use for the #occlusion texture.

**occlusion.value** = `value [0-255]`  
Sets a constant value for the 'occlusion' channel.

## Emissive

**emissive.texture** = `<file>`  
The relative filename to use for the #emissive texture.

**emissive.scale** = `value`  
The amount of scaling to apply to the emissive channel of the final texture.

**emissive.value** = `value [0-255]`  
Sets a constant value for the 'emissive' channel.

## Porosity

TODO

## SSS

TODO