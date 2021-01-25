Support for generating normal-maps is built-in to PixelGraph. They can be manually "baked" into the project, or automatically generated during publishing as-needed.

Filters:
- `sobel3` - This is the most commonly used filter for generating normal maps, and uses a simple Sobel3x3 filter.

- `sobel-high` - A variant of the Sobel3x3 filter using high-pass filtering on the kernel to produce "single-pixel" normals. This will limit normals to only being generated for "lower" pixels.

- `sobel-low` - A variant of the Sobel3x3 filter using low-pass filtering on the kernel to produce "single-pixel" normals. This will limit normals to only being generated for "higher" pixels.

- `variance` - An experimental filter using a combination of downsampling and variance-mapping to better capture both high and low frequency curves.

# Using the User Interface

TODO

# Using the Command Line

TODO
