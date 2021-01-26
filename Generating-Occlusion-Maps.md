Support for generating ambient-occlusion maps is built-in to PixelGraph. They can be manually "pre-baked" into the project, or automatically generated during publishing.

# Using the User Interface

<a href="https://github.com/null511/PixelGraph/raw/master/media/wiki/occlusion-properties.png">
<img src="https://github.com/null511/PixelGraph/raw/master/media/wiki/occlusion-properties.png" alt="Occlusion Properties" height="320" />
</a>

#### Properties
- **Texture** - Allows the file name of the occlusion texture to be manually set.
- **Value** - Sets a constant value for the occlusion channel when defined.
- **Scale** - Multiplies values of the occlusion channel by the defined value.

#### Filters
- `sobel3` - This is the most commonly used filter for generating normal maps, and uses a simple Sobel3x3 filter.

- `sobel-high` - A variant of the Sobel3x3 filter using high-pass filtering on the kernel to produce "single-pixel" normals. This will limit normals to only being generated for "lower" pixels.

- `sobel-low` - A variant of the Sobel3x3 filter using low-pass filtering on the kernel to produce "single-pixel" normals. This will limit normals to only being generated for "higher" pixels.

- `variance` - An experimental filter using a combination of down-sampling and variance-mapping to better capture both high and low frequency curves.

# Manual / Command-Line Usage
The following properties can be manually specified in the [[Material Properties]] file.

```yml
normal:
  filter: sobel3
  strength: 1.0
```

To pre-bake the normal map, you can run the following command.
```
pixelgraph generate normal <options>
```

TODO