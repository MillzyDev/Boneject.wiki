# Boneject Wiki

Boneject is a mod/library for BONELAB that creates and wraps an implementation of [Ninject](https://github.com/ninject/Ninject), a .NET Dependency Injector, in a way that works with the game.

Boneject manages the creation of scene-based Ninject Kernels, where it exposes components, that are commonly used/required by other mods, in the scene. These exposed components can then be injected into services and dependencies that mods create and load themselves. Boneject also provides methods for loading custom modules into pre-specified contexts, and exposing MonoBehaviours that are not exposed to the Ninject Kernel by default. Furthermore, Boneject also provides a series of adapters, that allow you to use different dependencies that serve the same purpose as a single type.

This allows mods that utilise Boneject to be expandable, flexible and loosely coupled in a way that makes sense.

In short: Boneject can make mod development easier, and improves the developer experience. *(subjective)*

## SiraUtil
Boneject is heavily based on and inspired by [SiraUtil](https://github.com/Auros/SiraUtil), a Beat Saber mod/library, created by [Auros](https://github.com/Auros), that wraps the base game's Zenject implementation, for the convenience of other mods. This project would not exist if it were not for SiraUtil; [Go show Auros some love!](https://ko-fi.com/auros)

# Where To Start
If you are brand new to the concept of dependency injection: it is highly recommended to read the [Dependency Injection](#dependency-injection) section.

If you are familiar with dependency injection and/or dependency injectors, but have not used Ninject or similar libaries before: I recommend you familarise yourself with it by reading the [Ninject Wiki](https://github.com/ninject/Ninject/wiki) or reading the [Ninject](#ninject) section of this wiki.

If you would like to learn how to use Boneject's "Mod Init Injection" system or are curious about how it works: Read the [Mod Init Injection]() section.

If you would like to learn how to use Boneject's Module loading or binding system or are curious about how it works: Read the [Creating Bindings](#creating-bindings) section.

For a list of frequently asked questions about Boneject, read the [FAQ](https://github.com/MillzyDev/Boneject/wiki/FAQ).

## Dependency Injection
For information regarding general dependency injection, the theory behind it and the advantages of using it: See the [Dependency Injection Overview Page]()

## Ninject
For information regarding Ninject, why this project uses it and features surrounding it: See the [Ninject Overview Page]()

## Creating Bindings
For information on creating and using bindings with Boneject: See the [Creating Bindings Page](https://github.com/MillzyDev/Boneject/wiki/Creating-Bindings)

## Utilising Mod Init Injection
For information about the Mod Init Injection system: See the [Mod Initialization Injection Page](https://github.com/MillzyDev/Boneject/wiki/Mod-Initialization-Injection)