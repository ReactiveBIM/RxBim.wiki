# Manual bootstrapping
## Creating Autodesk Revit applications

Create a class library project for target framework `.Net Framework 4.7.2`:

`dotnet new classlib -f net472`

Install two packages:

- `RxBim.Application.Revit` - `dotnet add package RxBim.Application.Revit`.
- `RxBim.Di.SimpleInjector` - `dotnet add package RxBim.Di.SimpleInjector`.

Create a class, e.g. `MyApp`, which inherits the `RxBimApplication` class. The class should contains two
methods `public PluginResult Start()` and `public PluginResult Shutdown()`
(if you don't create any or both methods you will take an error at compile time, look at
[ReactiveBIM Analyzers](Analysers.md)) section.
Look forward for example class:

 ```csharp
 using RxBim.Application.Revit;
 using RxBim.Shared;

public class MyApp : RxBimApplication
{
    public PluginResult Start()
    {
        TaskDialog.Show("MyApp", "App Started");
        return PluginResult.Succeeded;
    }

    public PluginResult Shutdown()
    {
        TaskDialog.Show("MyApp", "App finished");
        return PluginResult.Succeeded;
    }
}
```

## Creating Autodesk Revit commands

Create a class library project for target framework `.Net Framework 4.7.2`:

`dotnet new classlib -f net472`

Install two packages:

- `RxBim.Command.Revit` - `dotnet add package RxBim.Command.Revit`.
- `RxBim.Di.SimpleInjector` - `dotnet add package RxBim.Di.SimpleInjector`.

Create a class, e.g. `MyApp`, which inherits the `RxBimCommand` class. The class should contains two
methods `public PluginResult ExecuteCommand()`(if you don't create method you will take an
error at compile time, look at [ReactiveBIM Analyzers](Analysers.md)) section. Look at example class:

 ```csharp
using Autodesk.Revit.Attributes;
using Autodesk.Revit.UI;
using RxBim.Command.Revit;
using RxBim.Shared;

[Transaction(TransactionMode.Manual)]
public class MyApp : RxBimCommand
{
    public PluginResult ExecuteCommand()
    {
        TaskDialog.Show("MyApp", "Hello Revit!!!");
        return PluginResult.Succeeded;
    }
} 
```

## Creating Autodesk Autocad applications

##TBD

## Creating Autodesk Autocad commands

##TBD