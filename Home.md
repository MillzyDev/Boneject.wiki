# Boneject Wiki

Boneject is a mod/library for BONELAB that creates and wraps an implementation of [Ninject](https://github.com/ninject/Ninject), a .NET Dependency Injector, in a way that works with the game.

Boneject manages the creation of scene-based Ninject Kernels, where it exposes components, that are commonly used/required by other mods, in the scene. These exposed components can then be injected into services and dependencies that mods create and load themselves. Boneject also provides methods for loading custom modules into pre-specified contexts, and exposing MonoBehaviours that are not exposed to the Ninject Kernel by default. Furthermore, Boneject also provides a series of adapters, that allow you to use different dependencies that serve the same purpose as a single type.

This allows mods that utilise Boneject to be expandable, flexible and loosely coupled in a way that makes sense.

In short: Boneject can make mod development easier, and improves the developer experience. *(subjective)*

## SiraUtil
Boneject is heavily based on and inspired by [SiraUtil](https://github.com/Auros/SiraUtil), a Beat Saber mod/library, created by [Auros](https://github.com/Auros), that wraps the base game's Zenject implementation, for the convenience of other mods. This project would not exist if it were not for SiraUtil; [Go show Auros some love!](https://ko-fi.com/auros)

# Where To Start

## Creating Bindings
For information on creating and using bindings with Boneject: See the [Creating Bindings Page](https://github.com/MillzyDev/Boneject/wiki/Creating-Bindings)

## Utilising Mod Init Injection
For information about the Mod Init Injection system: See the [Mod Initialization Injection Page](https://github.com/MillzyDev/Boneject/wiki/Mod-Initialization-Injection)