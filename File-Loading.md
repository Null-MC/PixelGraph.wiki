MCPBRP supports two methods for structuring your resource packs PBR textures; global and local. Both can be used together if desired, but using the local structure is recommended.

## Global Structure

Allows textures to be stored without separation, and relies on file name suffixes for default texture matching. Requires a matching `<item-name>.pbr.properties` file to describe the [PBR mapping](?). This will be the most direct and easy way to transition to MCPBRP, but can be difficult to navigate with larger resource packs.

_TODO: add file suffix mappings_

```
~/assets/minecraft/textures/block/coal_block.png
~/assets/minecraft/textures/block/lantern.pbr.properties
~/assets/minecraft/textures/block/lantern.png
~/assets/minecraft/textures/block/lantern_h.png
~/assets/minecraft/textures/block/lantern_s.png
~/assets/minecraft/textures/block/sand.png
```

## Local Structure

Each PBR texture is stored in a separate folder named after the item. A `pbr.properties` file is required in this directory, and texture files are named after the material rather than the item. This structure allows better organization for large resource packs, but can be more difficult to manually transition to.

_TODO: add file name mappings_

```
~/assets/minecraft/textures/block/coal_block.png
~/assets/minecraft/textures/block/lantern/pbr.properties
~/assets/minecraft/textures/block/lantern/albedo.png
~/assets/minecraft/textures/block/lantern/height.png
~/assets/minecraft/textures/block/lantern/specular.png
~/assets/minecraft/textures/block/sand.png
```
