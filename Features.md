This is a list of supported and planned features, in no particular order.

* Engine
  * [x] ECS
  * [x] Job system
  * [ ] Console
    * [x] Variables
    * [ ] Console UI
  * [ ] Custom resource handlers
  * [ ] Animation
  * [ ] Extensions
  * [ ] Networking
  * [x] Lighting
    * [ ] Forward+ PBR
      * [x] Forward
      * [ ] Light culling
    * [ ] RTX
  * [ ] HTML/CSS/JS UI (will most likely be implemented as an extension)
  * [ ] Scripting
    * [x] ScriptHost component
    * [ ] Script interface
      * [x] Render
      * [ ] Resources
      * [x] System
      * [ ] Scene
      * [ ] Input
  * [x] SIMD 4x4 matrix & 4 component vector
    * [x] SSE
    * [x] Altivec
    * [x] NEON
  * [ ] Mipmap generation
  * [x] Asset downloader for limited platforms (UWP, iOS)
  * [x] Render passes
    * [x] Render API abstraction
  * [ ] Bullet physics integration

* Rendering
  * [ ] API abstraction layer
    * [x] Classic Rendering Pipeline
    * [ ] Mesh shaders
    * [ ] Ray tracing
    * [x] Compute
  * [ ] Direct3D12
  * [x] Vulkan
  * [x] Metal

* Assets
  * Audio
    * [x] Wave
    * [x] OGG
  * Textures
    * [x] JPG
    * [x] PNG
    * [x] DDS
    * [x] TGA
  * Models
    * [x] Engine format
    * [x] glTF
      * [ ] Load metallic/roughness map as RG instead of RGBA
  * Fonts
    * [x] Engine format

* Platform support
  * [x] 64-bit Windows 7 & up
  * [x] Linux
    * [x] x86_64
    * [ ] arm64
    * [ ] ppc, ppc64
  * [x] OpenBSD amd64
  * [x] FreeBSD amd64
  * [x] macOS
  * [ ] Xbox One (UWP)
  * [x] iOS
  * [ ] Nintendo Switch (with devkitPro)

* Input
  * Win32
    * [x] XInput2
    * [x] Win32 Raw Input
  * Linux
    * [ ] Controller support
  * Mac OS X
    * [x] Controller support
  * Cross-platform
    * [ ] SteamInput

* Editor
  * [ ] GUI
    * [ ] Cocoa / GNUstep
    * [ ] Motif
  * [ ] Model import
    * [ ] DAZ 3D
    * [x] glTF
    * [ ] FBX
  * [ ] Scene editor
  * [ ] Script editor
  * [ ] Script debugger