## Logging for ReactiveBim plugins

The framework supports a logging API. As a logging library we use [Serilog](https://serilog.net/).

## Basic usage

Install the `RxBim.Logs.Revit` package for Revit plugins (`dotnet add package RxBim.Logs.Revit`) or `RxBim.Logs.Autocad` package for Autocad plugins (`dotnet add package RxBim.Logs.Autocad`). Use `AddLogs()` extension method for `IContainer` to
add the logger into the DI container:

```csharp
public class Config : IApplicationConfiguration
{
    public void Configure(IContainer container)
    {
        container.AddLogs();
    }
}
```

The `ILogger` will be registered in the DI container.

## Default configuration

By default the framework adds logging for: 

- Completing the execution of the start method at the command
- Completing the execution of the start method at the application
- Completing the execution of the shutdown method at the application
- Or all the exceptions that throws before the completion of executions

Logs will be write to the `logs.txt` file in a plugin folder. All log messages will contain additional information such
as:

- Machine name
- Environment user name
- Operating system version
- Exception name and message, if it was thrown

## Additional configuration

Logging configuration available with the standard Serilog API, look
at [Serilog documentation](https://github.com/serilog/serilog/wiki/Configuration-Basics).