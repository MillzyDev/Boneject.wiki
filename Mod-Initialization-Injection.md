Sometimes, you may need dependencies when your mod is initialised. Boneject has you covered! By changing your main Mod class/entrypoint to inherit from `InjectableMelonMod` (`Boneject.MelonLoader.InjectableMelonMod`) instead of `MelonMod`, you can have dependencies constructed and injected into your Initialization method, especially for your mod!

# InjectableMelonMod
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