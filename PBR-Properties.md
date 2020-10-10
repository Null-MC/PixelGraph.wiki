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

---

**albedo.texture** = `<file>`  
The relative filename to use for the albedo texture.

**albedo.scale.r** = `value`  
The amount of scaling to apply to the red channel of the final albedo texture.

**albedo.scale.g** = `value`  
The amount of scaling to apply to the green channel of the final albedo texture.

**albedo.scale.b** = `value`  
The amount of scaling to apply to the blue channel of the final albedo texture.

**albedo.scale.a** = `value`  
The amount of scaling to apply to the alpha channel of the final albedo texture.

---

**height.texture** = `<file>`  
The relative filename to use for the height texture.

**height.scale.r** = `value`  
The amount of scaling to apply to the height channel of the final texture. Scaling is inverted so lower values will grow to white.

**height.scale.r** = `value`  
Sets a constant value for the 'height' channel. 