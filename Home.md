# Boneject Wiki

Boneject is a mod/library for BONELAB that wraps an implementation of Ninject into the game. But what does this mean? Whats is Ninject? Why would I use this? Is this a replacement for Harmony Patches? All of these will be answered.

Let's get these first few questions out of the way.

## FAQ
### What does Boneject actually do?
On the surface, it does nothing on it's own.

Under the hood, it patches certain classes that the game uses, that are seemingly used by the game as a "Dependency Root". 

In the patches, Boneject creates an instance of a "Module Loader", a class used for loading `NinjectModule`s that are registered to Boneject. The ModuleLoader contains a reference to a Ninject Kernel that is used for the scene. The patch then binds it's host class instance to the Kernel. The ModuleLoader then, loads the registered modules.

### What are modules?
Modules (or `NinjectModule`s) are a way of creating bindings. Creating a binding the way you "register" a dependency to the Kernel. They are passed into the Kernel using the `Load()` method. You can add your own code in there as well, giving you more flexibility with how you create your bindings.

### Is this a replacement for Harmony Patches?
Objectively, no. But if you do happen to need the dependency root that Boneject automatically binds to the Kernel, it technically can be. Harmony Patches still have their uses, even when implementing Boneject.

Boneject/Ninject can also be used for managing your own dependencies and/or the dependencies of other mods.

### Why would I use this?
Its easier to explain with an example. Lets say you have three classes: A, B, C, and D, that all depend on the previous class.
```csharp
class A {};

class B
{
    B(A a) { ... }
}

class C
{
    C(B b) { ... }
}

class D
{
    D(C c) { ... }
}
```
In order to create an instance of `D` you also need an instance of `C`, `B` and `A`. Often this involves having to create/resolve them yourself. Boneject/Ninject handles all that for you, as well as managing their lifecyles (unless marked as Transient and/or Constant).