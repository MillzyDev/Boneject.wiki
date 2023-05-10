Boneject provides two (2) ways of creating bindings that can be used for interacting with the game:
1. [Modules](https://github.com/MillzyDev/Boneject/wiki/Binding-With-Modules)
2. [Instructions](https://github.com/MillzyDev/Boneject/wiki/Binding-With-Instructions)

Both can be used for the same purpose, the difference is that modules are their own type and can have parameters that your mod can provide. Both methods allow you to have access to the current Kernel.

Both Ninject and Boneject provide ways of binding services and dependencies.

# Binding a Service

Binding is how you register a service with Ninject. You provide ninject the type of your service, and the types that it will be injected as. You can create a binding like so:
```csharp
Bind<MyService>().ToSelf();
```

## Scopes

Bindings are placed in a scope. The scope of a binding affects how it is resolved. Ninject defines three different scopes by default.
* Transient - Specifies that Ninject should construct a new service for each time it is requested.
* Thread - Specifies that Ninject should construct a new service for each thread and will re-use it for all activations on the same thread.
* Singleton - Specifies that Ninject should only construct one instance of the service and will re-use the instance for each activation.
If a scope is not specified, Ninject will default to the Transient scope. You can specify the scope by suffixing an the appropriate method to the creation of your binding:
```csharp
Bind<MyService>().ToSelf().InTransientScope();
Bind<MyOtherService>().ToSelf().InSingletonScope();
```
You can also specify your own custom scopes, using the `.InScope(Func<IContext,object> selectScope)` method. You will most likely never need to do this however.

## Targeted Binding

Sometimes you may want to provide a service to be injected as one of it's interfaces or superclasses. You can do so using the `.To<T>()` method.
```csharp
Bind<MyService>().To<IService>().InSingletonScope();
```
You can bind your service to multiple types like so:
```csharp
Bind<MyService>().To(typeof(MyService), typeof(IService)).InSingletonScope();
```

## Conditional Binding
You can restrict the types that a service can be injected into using Ninject's conditional binding methods. They are all straightforward, so we will only cover one of the methods, `WhenInjectedInto<T>()`.
```csharp
Bind<MyService>().To<IService>().WhenInjectedInto<MyManager>().InSingletonScope();
```
This ensures that `MyService` will only be injected as `IService` into types of `MyManager`.

You can also restrict when a service is injected completely, using the `When()` method. This can be useful for binding based on config values.
```csharp
Bind<MyService>().To<IService>().When(_ => config.FeatureEnabled).InSingletonScope();
```

## Extensions to Binding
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

## Binding MonoBehaviours
You cannot construct MonoBehaviours, so binding them is not as trivial. Boneject provides ways of injecting into your MonoBehaviours.

---
### `BindMonoBehaviourOnNewGameObject<T>()` and `BindMonoBehaviourOnNewGameObject(Type)`
Creates a new GameObject, adds your MonoBehaviour to it and injects into it.

---
### `BindMonoBehaviourOnGameObject<T>(out GameObject)` and `BindMonoBehaviourOnNewGameObject(Type, out GameObject)`
Same as above, but also outs the GameObject created.

---
### `BindMonoBehaviourOnGameObject<T>(GameObject)` and `BindMonoBehaviourOnNewGameObject(Type type, GameObject)`
Similar to the above ones, but on an existing GameObject.