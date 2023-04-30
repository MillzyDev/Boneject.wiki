Boneject provides two (2) ways of creating bindings that can be used for interacting with the game:
1. [Modules](https://github.com/MillzyDev/Boneject/wiki/Binding-With-Modules)
2. [Instructions](https://github.com/MillzyDev/Boneject/wiki/Binding-With-Instructions)

Both can be used for the same purpose, the difference is that modules are their own type and can have parameters that your mod can provide. Both methods allow you to have access to the current Kernel.

Both Ninject and Boneject provide ways of binding services and dependencies.

# Extensions to Binding
Boneject adds some extensions to make creating bindings easier and also support MonoBehaviours.

---
### `BindInterfacesTo<T>()` and `BindInterfacesTo(Type)`
Binds your service to all of it's interfaces.

---
### `BindInterfacesAndSelfTo<T>()` and `BindInterfacesAndSelfTo(Type)`
Similar to the one above, but it also includes your own type. So its like doing `Bind<TService>().ToSelf()` as well.

---
### `BindConstant<T>(T constant)` and `BindConstant(object constant)`
Same as doing:
```csharp
Bind<T>().ToConstant(t);
```

---
### `BindConstants(params object[])`
Binds all constants listed to themselves in the Singleton Scope.

---
### `BindConstantsInScope(Func<IContext, object>, params object[])`
Binds all constants listed to themseles in the specified scope.

## Unity Bindings (Boneject)
You cannot construct MonoBehaviours, so binding them is not as trivial. Boneject provides ways of injecting into your MonoBehaviours.

---
### `BindMonoBehaviourOnNewGameObject<T>()` and `BindMonoBehaviourOnNewGameObject(Type)`
Creates a new GameObject, adds your MonoBehaviour to it and injects into it.

---
### `BindMonoBehaviourOnNewGameObject<T>(out GameObject)` and `BindMonoBehaviourOnNewGameObject(Type, out GameObject)`
Same as above, but also outs the GameObject create.

---
### `BindMonoBehaviourOnGameObject<T>(GameObject)` and `BindMonoBehaviourOnNewGameObject(Type type, GameObject)`
Similar to the above ones, but on an existing GameObject.