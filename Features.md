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
  * [ ] Lighting
    * [ ] PBR
    * [ ] RTX path tracer
    * [ ] Forward+ on modern systems without RTX
    * [ ] Forward on systems without compute shaders
  * [ ] HTML/CSS/JS UI (will most likely be implemented as an extension)
  * [ ] Scripting
    * [x] ScriptHost component
    * [ ] Script interface
  * [ ] SIMD 4x4 matrix & 4 component vector
    * [ ] SSE
    * [ ] Altivec
    * [ ] NEON
    * All are mostly complete, need matrix inverse
  * [ ] Texture resize (LOD)
  * [ ] Asset downloader for limited platforms (UWP, iOS)
  * [ ] Scene Editor
  * [ ] Render graph
    * [ ] Render API abstraction
  * [ ] Use 16-bit indices where possible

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
      * [ ] Don't load metallic/roughness and normal maps if the renderer doesn't support them
  * Fonts
    * [x] Engine format

* Platform support
  * [x] 64-bit Windows 7 & up
    * [ ] Decrease minimum requirement to NT 5.0 (Windows 2000)
  * [x] Linux
    * [x] i386, x86_64
    * [x] arm64
    * [ ] ppc, ppc64
  * [ ] FreeBSD
    * [ ] x86_64
    * [ ] ppc
  * [ ] OpenBSD amd64
  * [ ] Solaris / Illumos
    * [ ] x86_64
    * [ ] SPARC
  * [x] Mac OS X
    * [ ] Support modern macOS
  * [x] Xbox One (UWP)
  * [ ] iOS
  * [ ] Nintendo Switch (with devkitPro)

* Input
  * Win32
    * [x] XInput2
    * [x] Win32 Raw Input
    * [ ] DirectInput8
  * Linux
    * [ ] Controller support
  * Mac OS X
    * [ ] Controller support

* Rendering Backends
  * [x] Direct3D12
    * [x] DXR
    * [ ] Forward+
    * [ ] Pipeline cache
  * [x] Direct3D9
  * [ ] Direct3D8
  * [x] OpenGL
    * [x] 4.6
    * [ ] 3.3
    * [ ] 2.0
    * [x] 1.5
    * [ ] Select shaders based on hardware capabilities
  * [ ] Vulkan
    * [x] Acceleration Structure management
    * [x] Resource staging
    * [ ] Shader binding table
    * [ ] Transient resources
    * [ ] RT pipeline
  * [ ] Metal