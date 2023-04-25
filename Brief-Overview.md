This briefly explains parts of Boneject that are most relevant to you.

# Bonejector
The Bonejector is a singleton class that manages the `BonejectKernel` and registering your modules. You will most likely only ever use this to install your own modules. Usually used as such:
```csharp
var bonejector = Bonejector.Instance;
bonejector.InstallModule<AppModule>(Context.App, _config, _otherConstructorArgument);
bonejector.InstallModule<MenuModule>(Context.Menu);
```

## Installing Modules
Two methods exist for installing your modules. One takes a `Boneject.Context` argument, the other takes a `Boneject.Context` argument and parameters needed to construct the module. They both take a type parameter that is the module you wish to install.
```csharp
// Will install to both the Hub and Game contexts.
bonejector.InstallModule<MyModule>(Context.Hub | Context.Game);

// For a module with a ctor like: MyOtherModule(string text, int number) { ... }
bonejector.InstallModule<MyOtherModule>(Context.Menu, "Foo", 20);
```