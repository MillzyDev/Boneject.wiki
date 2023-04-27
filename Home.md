# Boneject Wiki

Boneject is a mod/library for BONELAB that creates and wraps an implementation of [Ninject](https://github.com/ninject/Ninject), a .NET Dependency Injector, in a way that works with the game.

Boneject manages the creation of scene-based Ninject Kernels[^1], where it exposes components, that are commonly used/required by other mods[^2], in the scene. These exposed components can then be injected[^3] into services and dependencies that mods create and load themselves. Boneject also provides methods for loading custom modules[^4] into pre-specified contexts, and exposing MonoBehaviours that are not exposed[^5] to the Ninject Kernel by default. Furthermore, Boneject also provides a series of adapters[^6], that allow you to use different dependencies that serve the same purpose as a single type.

[^1]: A Ninject Kernel is a "super-factory", it handles the resolution, construction and lifecycle of dependencies specified through "Bindings".

[^2]: This usually includes the `RigManager`, any form of `GameControl`, and other objects related to the player. For a full list of objects and types that are exposed by default in each context, see the [Default Exposed Types] page.

[^3]: Injecting a dependency is more or less implicitly assigning a value to fields and properties that request said dependency. Injection can also be done at construction (which should be done by default), and in "Inject Methods".

[^4]: Mods register their modules Type and the "Context" in which they want to load the module. The modules are constructed just before they are loaded into the Kernel. Mods can also specify arguments that can be passed into the module's constructor.

[^5]: Not bound to the current kernel.

[^6]: Boneject Adapters allow similar types to be used as a singular type. Especially useful for GameControl classes.

This allows mods that utilise Boneject to be expandable, flexible and loosely coupled in a way that makes sense.

In short: Boneject can make mod development easier, and improves the developer experience. *(subjective)*

## SiraUtil
Boneject is heavily based and inspired on [SiraUtil](https://github.com/Auros/SiraUtil), a Beat Saber mod/library, created by [Auros](https://github.com/Auros), that wraps the base game's Zenject implementation, for the convenience of other mods. This project would not exist if it were not for SiraUtil; [Go show Auros some love!](https://ko-fi.com/auros)