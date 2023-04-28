# Frequently Asked Questions (FAQ)

#### This is in my mods folder, do I need it?
Probably, usually Boneject is essential for the mods that use it to function. Removing it would prevent those mods from loading.

#### What is Boneject?
Boneject is a mod/library for BONELAB that creates and wraps an implementation of [Ninject](https://github.com/ninject/Ninject), a .NET Dependency Injector, in a way that works with the game.

Boneject manages the creation of scene-based Ninject Kernels, where it exposes components, that are commonly used/required by other mods, in the scene. These exposed components can then be injected into services and dependencies that mods create and load themselves.

#### Is Boneject a MelonLoader replacement?
No. It doesnt load mods.

#### Is Boneject a replacement for Harmony Patches?
Yes and no. It can be used in some places where you would use a Harmony Patch, but Harmony Patches still have their uses.

#### What is a Dependency Injection?
Dependency Injection is a design pattern in which objects recieve other objects that they depend on. It ensures that an object that depends on a service should not need to know how to retrieve or construct that service. This leads to programs that utilise it being [loosely coupled](https://en.wikipedia.org/wiki/Loose_coupling).

#### Why was Boneject created?
I wanted to use DI for creating BONELAB mods. Simple as.

#### Why use Ninject over other DI libraries?
Before making BONELAB mods, I made Beat Saber mods. Beat Saber uses Zenject as a DI framework designed for Unity. When I was creating Boneject, I wanted to use something familliar, Ninject is similar-ish to Zenject.