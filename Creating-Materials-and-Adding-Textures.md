# Using the User Interface

No features currently exist in the UI for adding materials or textures. See the section below for manual usage.

# Manual / Command-Line Usage

Materials can be manually created by making a folder named after the target item, and adding an empty text file named `pbr.yml`. See [[Material Properties]] for further material options.

To add textures, simply add the files to the materials folder and make sure they are named after the matching channel. See [[Texture Naming]] for more details.

```
~/assets/minecraft/textures/blocks/bricks/pbr.yml
                                        ~/albedo.png
                                        ~/height.png
                                        ~/normal.png
```