# Configuration

## The DI container configuration

The framework provides access for configuration dependencies in the [DI container](DependecyInjection.md). You should
implement the `ICommandConfiguration` interface for commands or the `IApplicationConfiguration` interface for
applications, the both interfaces contains only one method - ` void Configure(IContainer container);` - in this method
will be passed the current instance of the DI container. You can register dependencies using extension methods
for `IContainer` which provides the framework.

## The application configuration

The framework provides access to configuration like in ASP.NET Core applications. You can use one or
more [configuration providers](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration/?view=aspnetcore-6.0#cp)
.

### Default configuration

By default the framework reads configuration from `appsettings.{ProjectName}.json` where `{ProjectName}` is the name of
the application or command project.

### Additional configurations

You can register additional configuration using extension method `AddConfiguration()` for `IContainer`.

