# AssambraEngine
[![Release][release-shield]][release-url]
[![Stargazers][stars-shield]][stars-url]
[![Discord][discord-shield]][discord-url]
[![Wiki][wiki-shield]][wiki-url]
[![Issues][issues-shield]][issues-url]
[![Discussions][discussions-shield]][discussions-url]
[![Downloads][downloads-shield]][downloads-url]
[![Unit Tests][tests-shield]][tests-url]

**A lightweight, high-performance 3D Game Engine built from scratch with C++20, .NET 11 (C# 14), EnTT ECS, and Jolt Physics.**

AssambraEngine is designed for fast iteration, minimal memory footprint, zero-GC scripting, and scalable multiplayer games—without launcher bloat, telemetry, or hidden black-box formats.

![AssambraEngine Editor Overview with Scene View, Hierarchy, and Inspector][editor-overview]

---

## Key Highlights

* **Ultra-Light Footprint & Instant Startup:** Cold-starts in under a second with ~48 MB baseline RAM (In-Process .NET 11 CoreCLR + C++20 runtime).
* **Modern C# 14 (.NET 11) Scripting:**
  * Zero-allocation C++/C# interop via unmanaged structs, `Span<T>`, cached handles, and `[UnmanagedCallersOnly]`.
  * Unloadable `CollectibleScriptLoadContext` for instant live hot-reload without file locks or project folder clutter.
  * Clean lifecycle & base classes (`Behavior`, `SceneSystem` for global scene logic without dummy GameObjects, and `EditorWindow` for custom dockable editor tools).
* **Data-Oriented Architecture:** Powered by **EnTT** (cache-friendly sparse-set ECS) and multi-threaded **Jolt Physics**.
* **Human-Readable & Git-Friendly:** Plaintext `.scene`, `.prefab`, and `.mat` files—no `.meta` files or opaque GUIDs.

<!--
## Preview & Workflow

| Live .NET 11 C# Hot-Reload | Jolt Physics & Collider Gizmos | Modular Inspector & Content Browser |
| :---: | :---: | :---: |
| ![Live .NET 11 C# Script Hot-Reload during Play Mode][hot-reload-demo] | ![Jolt Physics 3D Collider Wireframes and Dynamic Lighting][physics-gizmos] | ![Declarative Inspector and Content Browser Workflow][inspector-preview] |
-->


---

## Roadmap & Status

AssambraEngine is currently in active pre-release development (`v0.2.0` Milestone — `v0.1.0` available now):

- [x] C++20 Core, DirectX 11 RHI, EnTT ECS & automated unit tests
- [x] Jolt Physics integration (Static, Kinematic, Dynamic, Box/Sphere/Capsule colliders & gizmos)
- [x] Docking Editor (Scene, Game, Hierarchy, Modular Inspector, Content Browser, Console)
- [x] In-Process .NET 11 CoreCLR hosting, `AssambraEngine.dll` (`ScriptCore`) & live hot-reload
- [ ] Full 6-hook C# lifecycle, declarative Inspector attributes (`[Expose]`, `[Range]`, `[Group]`, `[ShowIf]`, `[Required]`, `[Button]`) & `SceneSystem`
- [ ] Physics collision/trigger event callbacks (`IOnCollision`, `IOnTrigger`) & `CharacterVirtual` controller
- [ ] Built-in Model Context Protocol (MCP) command bridge with Undo/Redo support
- [ ] Standalone Windows Runtime build (`AssambraRuntime.exe` & headless `--server`)
- [ ] Built-in Zero-GC .NET 11 Multiplayer Networking module
- [ ] GPU Terrain, Foliage Instancing & DX12 / Vulkan RHI backends

---

## Download, Community & Feedback

 **Releases:** Check the [Releases](../../releases) section for pre-built Windows **Editor** binaries (`v0.1.0` pre-release available now).
* **Community:** Join our [Discord Server](https://discord.gg/MDmd4dUS5y) to chat, share feedback, and follow development updates.
* **Issues & Feature Requests:** Found a bug or have an idea? Open an [Issue](../../issues) or join the [Discussions](../../discussions)!

---

## License & Third-Party Libraries

AssambraEngine is proprietary software (public preview releases will be free to use; see `LICENSE` upon first binary release).  
Built with awesome open-source libraries including **EnTT**, **Jolt Physics**, **Dear ImGui**, **ImGuizmo**, **Assimp**, **nlohmann/json**, and **doctest** — see `THIRD_PARTY_LICENSES.md` for full attributions.

<!-- DOCUMENT VARIABLE-->

[release-shield]: https://img.shields.io/github/v/release/Assambra/AssambraEngine?style=for-the-badge&include_prereleases
[release-url]: https://github.com/Assambra/AssambraEngine/releases

[stars-shield]: https://img.shields.io/github/stars/Assambra/AssambraEngine?style=for-the-badge
[stars-url]: https://github.com/Assambra/AssambraEngine/stargazers

[discord-shield]: https://img.shields.io/discord/698638538534682644?style=for-the-badge&logo=discord&logoColor=white
[discord-url]: https://discord.gg/MDmd4dUS5y

[wiki-shield]: https://img.shields.io/badge/wiki-documentation-blue?style=for-the-badge&logo=github
[wiki-url]: https://github.com/Assambra/AssambraEngine/wiki

[issues-shield]: https://img.shields.io/github/issues/Assambra/AssambraEngine?style=for-the-badge&logo=github
[issues-url]: https://github.com/Assambra/AssambraEngine/issues

[discussions-shield]: https://img.shields.io/github/discussions/Assambra/AssambraEngine?style=for-the-badge&logo=github
[discussions-url]: https://github.com/Assambra/AssambraEngine/discussions

[downloads-shield]: https://img.shields.io/github/downloads/Assambra/AssambraEngine/total?style=for-the-badge&logo=github
[downloads-url]: https://github.com/Assambra/AssambraEngine/releases

[tests-shield]: https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/Assambra/AssambraEngine/badges/tests-badge.json&style=for-the-badge
[tests-url]: https://github.com/Assambra/AssambraEngine/releases

[editor-overview]: docs/images/editor-overview.png
<!--
[hot-reload-demo]: docs/images/hot-reload-demo.gif
[physics-gizmos]: docs/images/physics-gizmos.png
[inspector-preview]: docs/images/inspector-preview.png
-->