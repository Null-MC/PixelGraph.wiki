To publish a Resource Pack one or more [Pack Profiles](Pack-Profile-Properties) must be created. Each profile contains a set of parameters used to publish your project content to a ready-to-use Resource Pack.

# Using the User Interface

TODO

# Manual / Command-Line Usage

Pack Profile files should be stored in the project root, named with suffix `.pack.yml` - ie, `default.pack.yml`. For `encoding` details, see [[?]].

```yml
edition: Java
format: 6
description: Just a sample resource pack.
tags: PBR LAB1.3 x64
texture-size: 64
texture-scale: 0.5
auto-generate-normal: true
auto-generate-occlusion: false
encoding:
  format: lab-1.3
  sampler: average
  alpha: {}
  diffuse-red: {}
  diffuse-green: {}
  diffuse-blue: {}
  albedo-red: {}
  albedo-green: {}
  albedo-blue: {}
  height: {}
  occlusion: {}
  normal-x: {}
  normal-y: {}
  normal-z: {}
  specular: {}
  smooth: {}
  rough: {}
  metal: {}
  porosity: {}
  sss: {}
  emissive: {}
```
