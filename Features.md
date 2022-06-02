This is a list of supported and planned features, in no particular order.

* Engine
  * [x] ECS
  * [x] Job system
  * [x] Console
    * [x] Variables
    * [x] Console UI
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
  * [x] Scripting
    * [x] Script component
    * [x] Script system
    * [x] Script interface
      * [x] Render
      * [x] Resources
      * [x] System
      * [x] Scene
      * [x] Input
  * [x] SIMD 4x4 matrix & 4 component vector
    * [x] SSE
    * [x] Altivec
    * [x] NEON
  * [x] Mipmap generation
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
  * [ ] OpenGL
  * [x] Vulkan
  * [x] Metal

* Platform support
  * [x] 64-bit Windows 7 & up
  * [x] Linux
    * [x] x86_64
    * [x] arm64
    * [ ] ppc, ppc64
  * [x] OpenBSD amd64
  * [x] FreeBSD amd64
  * [x] macOS
  * [ ] Xbox One (UWP)
  * [x] iOS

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
    * [ ] Win32
  * [ ] Model import
    * [ ] DAZ 3D DUF
    * [x] glTF
    * [ ] FBX
  * [ ] Scene editor
  * [ ] Script editor
  * [ ] Script debugger
  * [ ] Assets
    * Models
      * [ ] Daz3D DUF
      * [ ] glTF
        * [x] load glTF files
        * [ ] convert texture files
      * [ ] FBX
    * Audio
      * [x] Wave
      * [x] OGG
    * Textures
      * [x] JPG
      * [x] PNG
      * [x] DDS
      * [x] TGA
      * [x] HDR