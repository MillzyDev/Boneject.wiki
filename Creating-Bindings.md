Boneject provides two (2) ways of creating bindings that can be used for interacting with the game:
1. [Modules](https://github.com/MillzyDev/Boneject/wiki/Binding-With-Modules)
2. [Instructions](https://github.com/MillzyDev/Boneject/wiki/Binding-With-Instructions)

Both can be used for the same purpose, the difference is that modules are their own type and can have parameters that your mod can provide. Both methods allow you to have access to the current Kernel.

Both Ninject and Boneject provide ways of binding services and dependencies.

# Scopes
## Ninject

### Transient Scope (Default)
A new instance of your service will be created for every class that requests it.

### Singleton Scope
Only one instance of your service will be created and re-used for every class that requests it.

### Thread Scope
Only one instance of your class will be created per thread and re-used for every class that requests it on said thread/

# Bindings
## Ninject
### Bind<TService>()
Starts the creation of a binding. Nothing special.

## Boneject
### BindInterfacesTo<TService>()
Binds your service to all of it's interfaces. Say your service implements IService1 and IService2, this does the equivalent of:
```csharp
Bind(typeof(IService1), typeof(IService2).To<TService>();
```

### BindInterfacesAndSelfTo<TService>()
Similar to the one above, but it also includes your own type. So its like doing `Bind<TService>().ToSelf()` as well.
```csharp
Bind(typeof(IService1), typeof(IService2), typeof(TService)).To<TService>();
```

### BindConstant<TService>(TService instance)
Same as doing:
```csharp
Bind<TService>().ToConstant(instance);
```

### BindConstants(params object[] constants)
Binds all constants listed in the Singleton Scope. Think of it like:
```csharp
foreach (var constant in constants)
{
    Bind(constant.GetType()).ToConstant(constant).InSingletonScope();
}
```

# Unity Bindings (Boneject)
You cannot construct unity components, so binding them is not as trivial. Boneject provides ways of injecting into unity components, usually MonoBehaviours.

### BindComponentOnNewGameObject<T>()
Creates a new game object, adds and disables the components, injects into the component, binds the component instance, re-enables the component and then returns the binding. 

The flow of events on the component will look like this:
1. Default Constructor - Component is added
2. Awake()
3. OnDisable() - Component is disabled.
4. Method Injection - Component instance is injected into.
5. Property Injection
6. OnEnable() - Component is re-enabled.
7. Start()
8. Update()
... etc.

### BindComponentOnNewGameObject<T>(out GameObject gameObject)
Same as above, except you can get the game object that your component was added to.

### BindComponentOnExistingGameObject<T>(GameObject gameObject)
Same as above, except your component is added onto an existing game object, rather than creating a new one.