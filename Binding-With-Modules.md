[Modules](https://github.com/ninject/Ninject/wiki/Modules-and-the-Kernel) represent a group of bindings. They can be used to organise your bindings in a more readable way, as well as making the binding service not look like a monster. You can "register" modules with Boneject, which will then get instructed and loaded along side a "BaseModule" used for loading objects that are exposed by default and also as a key for loading your modules.

Modules are loaded by Boneject after types have been exposed and before binding instructions are invoked.

# Creating a Module
Modules used in mods are typically quite simple. They usually just bind a bunch of services and dependencies in the load function, like so:
```csharp
using MyMod;
using Ninject.Modules;

namespace MyMod.Modules; // C# 10.0+

class MyModule : NinjectModule // You can also inherit INinjectModule, but its usually easier to just use NinjectModule
{
    public override void Load() 
    {
        Bind<SingletonService>().ToSelf().InSingletonScope();
        Bind<TransientService>().ToSelf().InTransientScope();
        Bind<NonInjectableService>().ToConstant(new NonInjectableService()).InSingletonScope();
    }
}
```
In most cases, this will do everything you need it to.

If you need to pass arguments into your module on construction: Boneject can create your module with constructor arguments.
```csharp
using MyMod;
using Ninject.Modules;

namespace MyMod.Modules; // C# 10.0+

class MyModule : NinjectModule // You can inherit INinjectModule instead, but its usually easier to just use NinjectModule
{
    private readonly string _name;

    public MyModule(string name)
    {
        _name = name;
    }

    public override void Load() 
    {
        Bind<SingletonService>().ToSelf().InSingletonScope();
        Bind<TransientService>().ToSelf().InTransientScope();
        Bind<NonInjectableService>().ToConstant(new NonInjectableService(_name)).InSingletonScope();
    }
}
```
You will need to specify these arguments when registering your module.

# Registering a Module

To register your module, you will need to use the Bonejector class. Bonejector instances are created for each mod that request them. It is recommended you use the [Mod Initialization Injection](#getting-the-bonejector-using-mod-init-injection) system for retrieving your mod's Bonejector, but you can [create one and register it manually](#creating-the-bonejector-manually) if you do not wish to use Mod Initialization Injection.

-----

To register a module with the Bonejector: you use the `Load<T>(Context, ...)` method. Where T is your module's type and Context is the "location" that your module will be loaded into; it represents the "Base Module" that your module will be loaded along side with. You register your module like so:
```csharp
bonejector.Load<MyModule>(Context.Player);
```
I mentioned that you need to specify arguments for your module when constructing it, you also do that with the `Load<T>()` method, its as simple as just adding it as a parameter when calling the method.
```csharp
bonejector.Load<MyModule>(Context.Player, "A super cool argument");
```

The context that you add here will affect where your module will get loaded. 
Sometimes you may want to have your module be loaded in multiple places. `Context` can be treated like flags, so you can specify multiple locations like so:
```csharp
bonejector.Load<MyModule>(Context.Player | Context.Loading), "A super cool argument");
```

## The App Context
The app context is loaded at `OnLateInitializeMelon` or equivalent. By default, no dependencies are exposed here. The App Context is used for creating a "base kernel". Dependencies that are bound in the app context will be available in all subsequent contexts.

-----

## Getting the Bonejector using Mod Init Injection
```csharp
using Boneject.MelonLoader;
using Boneject.MelonLoader.Attributes;
using Boneject.Ninject;

namespace MyMod; // C# 10.0+

public class Mod : InjectableMelonMod
{
    [InitializeMod]
    public void OnInitializeMod(Bonejector bonejector)
    {
        ...
    }
}
```

## Creating the Bonejector Manually
```csharp
using MelonLoader;
using Boneject.Ninject;

namespace MyMod; // C# 10.0+

public class Mod : MelonMod
{
    public void OnInitializeMelon()
    {
        Bonejector bonejector = new Bonejector(Info);
        bonejector.ManualRegister();

        ...
    }
}
```