# Boneject Wiki

Boneject is a mod/library for BONELAB that wraps an implementation of Ninject into the game. 

Boneject manages the creation of scene-based Ninject Kernels, where it exposes types that are commonly used in the scene, that can be injected into services and dependencies that mods load themselves. Boneject also provides methods for loading custom modules into pre-specified contexts, and exposing MonoBehaviours that are not exposed to the Ninject Kernel by default. Furthermore, Boneject also provides a series of adapters, that allow you to use different dependencies that serve the same purpose as a single type.

This allows mods that utilise Boneject to be expandable, flexible and loosely coupled in a way that makes sense.

Boneject is heavily based and inspired on [SiraUtil](https://github.com/Auros/SiraUtil), a Beat Saber mod/library, created by [Auros](https://github.com/Auros) that wraps the base game's Zenject implementation, for the convenience of other mods. This project would not exist if it were not for SiraUtil; [Go show Auros some love!](https://ko-fi.com/auros).