Sometimes, you may need dependencies when your mod is initialised. Boneject has you covered! By changing your main Mod class/entrypoint to inherit from `InjectableMelonMod` (`Boneject.MelonLoader.InjectableMelonMod`) instead of `MelonMod`, you can have dependencies constructed and injected into your Initialization method, especially for your mod!

# Using InjectableMelonMod
Boneject defines a small implementation of the default `MelonMod` class, and replaces the `OnInitializeMelon` method. The origial method is not accessible by the implementation of `InjectableMelonMod`. So how do you initialize your mod then? Instead of overriding `OnInitializeMelon`, create a public method and mark it with the `OnInitialize` attribute (`Boneject.MelonLoader.Attributes.OnInitializeAttribute`). An example is shown below:
```csharp
using Boneject.MelonLoader;
using Boneject.MelonLoader.Attributes;

namespace MyMod; // C# 10.0+

class Mod : InjectableMelonMod
{
    [OnInitialize]
    public void OnModInitialize()
    {
    }
}
```
You can still override other `MelonMod` methods, as you normally would. So how do you inject dependencies into here? `OnInitializeAttribute` is treated as if it were an `InjectAttribute`, so treat is like you would when doing regular method injection with Ninject. By default, you can access your mod's `Bonejector`.
```csharp
using Boneject.MelonLoader;
using Boneject.MelonLoader.Attributes;
using Boneject.Ninject;

namespace MyMod; // C# 10.0+

class Mod : InjectableMelonMod
{
    [OnInitialize]
    public void OnModInitialize(Bonejector bonejector)
    {
    }
}
```
If the dependency requested does not exist, it will be injected as null.

# Adding Your Own Dependencies
In order to add your own dependency, you need to create a method to construct said dependency. This method takes one argument, being the `InjectableMelonMod` instance that the dependency you are constructing will be injected to. For this example, we will create a method that "constructs" the mod's name.
```csharp
public object? ConstructModName(InjectableMelonMod mod)
{
    return mod.Info.Name;
}
```
To tell Boneject to construct your dependency, you need to register it in the `ModInitInjector`, I recommend doing this in your initialization method, but nothing should break if you do it in the early initialization stage, so you can do it then if you wish.
```csharp
using Boneject.MelonLoader;
using MelonLoader;

namespace MyMod; // C# 10.0+

class Mod : MelonMod // (you can also use InjectableMelonMod, nothing should break)
{
    public override void OnInitializeMelon()
    {
        ModInitInjector.AddInjector(ConstructModName);
    }

    public object? ConstructModName(InjectableMelonMod mod)
    {
        return mod.Info.Name;
    }
}
```