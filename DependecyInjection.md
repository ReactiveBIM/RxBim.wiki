The framework provides access to a DI container with `IContainer` abstraction. Currently the framework provides two
implementation of `IContainer`:

- [**Simple Injector**](https://simpleinjector.org/)
- [**Service
  Provider**](https://docs.microsoft.com/ru-ru/dotnet/api/microsoft.extensions.dependencyinjection.serviceprovider?view=dotnet-plat-ext-6.0)

## Installation

To use one of this implementations just install the corresponding package:

- `dotnet add package RxBim.Di.SimpleInjector`
- `dotnet add package RxBim.Di.ServiceProvider`

## Usage

All requestable services must be registered in a plugin configuration except base objects which provides current CAD/BIM
software, look at [configuration](https://github.com/ReactiveBIM/RxBim/wiki/Configuration) section.

### Applications

Both methods of the `RxBimApplicaiton` class supports method injection, you can inject any service into `Start`
or `Shutdown` methods parameters:

```csharp
public class MyApp : RxBimApplication
{
    public PluginResult Start(Document doc)
    {
        TaskDialog.Show("MyApp", doc.Title);
        return PluginResult.Succeeded;
    }

    public PluginResult Shutdown(ISomeService service)
    {
        TaskDialog.Show("MyApp", service.SayGoodBye());
        return PluginResult.Succeeded;
    }
}
```

### Commands

The `ExecuteCommand` method of the `RxBimCommand` class supports method injection, you can inject any service into the
method parameters:

```csharp
[Transaction(TransactionMode.Manual)]
public class MyCmd : RxBimCommand
{
    public PluginResult ExecuteCommand(Document doc, ISomeService service)
    {
        service.CloseDocument(doc);
        return PluginResult.Succeeded;
    }
} 
```

## Custom DI container implementation

If you want to use another implementation of DI container you must specify it in two steps:

- Implement the `IContainer` interface.
- Implement the `IContainerResolver` interface to specify the framework how to initialize the container.

## Transactions

If you want to use [transaction proxies](https://github.com/ReactiveBIM/RxBim/wiki/Transactions) your own container implementation should also implement
the `ITransactionProxyProvider` interface.