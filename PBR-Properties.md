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

## Albedo

**albedo.texture** = `<file>`  
The relative filename to use for the #albedo texture.

**albedo.scale.r** = `value`  
The amount of scaling to apply to the red channel of the final albedo texture.

**albedo.scale.g** = `value`  
The amount of scaling to apply to the green channel of the final albedo texture.

**albedo.scale.b** = `value`  
The amount of scaling to apply to the blue channel of the final albedo texture.

**albedo.scale.a** = `value`  
The amount of scaling to apply to the alpha channel of the final albedo texture.

## Height

**height.texture** = `<file>`  
The relative filename to use for the #height texture.

**height.scale** = `value`  
The amount of scaling to apply to the height channel of the final texture. Scaling is inverted so lower values will grow to white.

**height.value** = `value [0-255]`  
Sets a constant value for the 'height' channel.

## Normal

**normal.texture** = `<file>`  
The relative filename to use for the #normal texture.

**normal.strength** = `value`  
The strength value to apply when generating normals from a height channel. Default value is 1.0

**normal.value.x** = `value [0-255]`  
Sets a constant value for the 'normal-X' channel.

**normal.value.y** = `value [0-255]`  
Sets a constant value for the 'normal-Y' channel.

**normal.value.z** = `value [0-255]`  
Sets a constant value for the 'normal-Z' channel.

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