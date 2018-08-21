- Add config option to change font TTF file
- Enable optional HLSL/GLSL shader dumping in release builds
  Seperate this feature into a commandline tool in the future.
- Support radio button controls and sliders
- Display little info about every effect
- Detect ALT-TAB and try to avoid shader recompiles (only technically possible for DX11 and OpenGL)
- Do not load disabled effects upon activation. Only Enabled and those on standby.
- Allow seperate sets of preprocessor defines for each effect.
  It should at least be possible to have to user select a texture to use with an effect.
- Implement some sort of shader caching to avoid duplicates.
- Support Vulkan
- Support DirectX 12

- Enlist aid of helpful programmer to port to Linux or Mac