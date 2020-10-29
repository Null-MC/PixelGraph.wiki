- **occlusion.texture** = `<file>`  
The relative filename to use for the #occlusion texture.

- **occlusion.value** = `value [0-255]`  
Sets a constant value for the 'occlusion' channel.

- **occlusion.scale** = `value`  
Applies scaling to the 'occlusion' channel. The default value is `1.0`.

- **occlusion.z-scale** = `value`  
Used by the occlusion generator to scale the input values from the height texture. The default value is `16`.

- **occlusion.z-bias** = `value`  
Used by the occlusion generator to add a positive offset from the input values of the height texture. The default value is `0.1`.

- **occlusion.quality** = `value [0.0 - 1.0]`  
Defines the number of rays to test as a percentage of a circle. A value of `0` will test only 4 rays, one in each horizontal compass direction. A value of `1` will test 32,400 rays, one for each angle of a hemisphere (360 x 90). The default value is `0.1`, which is ~351 rays.

- **occlusion.steps** = `value`  
Used by the occlusion generator to specify the number of steps from the origin to test along each ray. The default value is `32`.
