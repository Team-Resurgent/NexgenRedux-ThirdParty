# Nexgen Redux: third-party libraries

The libraries the [Nexgen Redux](https://github.com/Team-Resurgent/NexgenRedux) engine is built with, each a copy kept here,
checked out by the engine at `engine/third_party`. Nothing is downloaded or searched for when the engine is built; the engine's
`cmake/CheckSelfContained.cmake` lists which folders may be here.

Each folder's `README.md` (or `VERSION.txt`) says where it is from, which version, and what of it is kept; its licence is beside it.

| Folder | What | Version |
|---|---|---|
| `android_native_app_glue` | Android's native activity, on a thread of its own | NDK r27c |
| `angelscript` | The scripting language | 2.39.0 |
| `brotli` | WOFF 2 fonts' decoder (the cook tool) | v1.1.0 |
| `cgltf` | glTF models | |
| `dr_libs` | WAV, MP3 and FLAC | |
| `glslang` | GLSL to SPIR-V (Vulkan, Metal) | vulkan-sdk-1.4.363.0 |
| `libogg`, `libvorbis` | Ogg Vorbis | 1.3.6, 1.3.7 |
| `mbedtls` | TLS | 3.6.8 |
| `miniaudio` | Sound on the desktop | 0.11.26 |
| `pl_mpeg` | MPEG-1 films | |
| `spirv_cross` | SPIR-V to Metal's shading language | vulkan-sdk-1.4.363.0 |
| `ssfn` | Scalable fonts | |
| `stb` | Pictures, and more | |
| `ufbx` | FBX models | |
| `volk` | Vulkan's loader | vulkan-sdk-1.4.363.0 |
| `vulkan` | Vulkan's headers | vulkan-sdk-1.4.363.0 |

Kept unmodified, so that a new version is a copy over the old one, but for cgltf, which reads its numbers the same way on a
big-endian machine (the Xbox 360).
