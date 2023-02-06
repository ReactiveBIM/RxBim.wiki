## The DI container configuration

The framework provides access for configuration dependencies in the [DI container](https://github.com/ReactiveBIM/RxBim/wiki/Dependecy-injection). You should
implement the `ICommandConfiguration` interface for commands or the `IApplicationConfiguration` interface for
applications, the both interfaces contains only one method - ` void Configure(IContainer container);` - in this method
will be passed the current instance of the DI container. You can register dependencies using extension methods
for `IContainer` which provides the framework.

### Default DI container configuration

By default the framework register some CAD/BIM dependent objects in the container.

#### For Autodesk Revit commands:

- [ExternalCommandData](https://www.revitapidocs.com/2022/e9aab085-720f-b924-3ace-1f3c33d95d44.htm)
- [UIApplication](https://www.revitapidocs.com/2022/51ca80e2-3e5f-7dd2-9d95-f210950c72ae.htm)
- [Application](https://www.revitapidocs.com/2022/94db8ea8-d2c3-5e71-8030-466bcb8e4426.htm)
- [UiDocument](https://www.revitapidocs.com/2022/295b48c8-0571-ad5c-eead-baea84a6787c.htm)
- [Document](https://www.revitapidocs.com/2022/ab1718f9-45fb-b3d3-827e-32ff81cf929c.htm)

#### For Autodesk Revit applications:

- [UIControlledApplication](https://www.revitapidocs.com/2022/4638c568-a118-1d57-ceed-a57595202644.htm)
- [UIApplication](https://www.revitapidocs.com/2022/51ca80e2-3e5f-7dd2-9d95-f210950c72ae.htm)
- [Application](https://www.revitapidocs.com/2022/94db8ea8-d2c3-5e71-8030-466bcb8e4426.htm)
- [UiDocument](https://www.revitapidocs.com/2022/295b48c8-0571-ad5c-eead-baea84a6787c.htm)
- [Document](https://www.revitapidocs.com/2022/ab1718f9-45fb-b3d3-827e-32ff81cf929c.htm)

#### For Autodesk Autocad commands:

- [Document](https://help.autodesk.com/view/OARX/2022/ENU/?guid=OARX-ManagedRefGuide-Autodesk_AutoCAD_ApplicationServices_Document)
- [Database](https://help.autodesk.com/view/OARX/2022/ENU/?guid=OARX-ManagedRefGuide-Autodesk_AutoCAD_DatabaseServices_Database)
- [Editor](https://help.autodesk.com/view/OARX/2022/ENU/?guid=OARX-ManagedRefGuide-Autodesk_AutoCAD_EditorInput_Editor)

#### For Autodesk Autocad applications:

- [DocumentCollection](https://help.autodesk.com/view/OARX/2022/ENU/?guid=OARX-ManagedRefGuide-Autodesk_AutoCAD_ApplicationServices_DocumentCollection)

## The application configuration

The framework provides access to configuration like in ASP.NET Core applications. You can use any of [configuration providers](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration/?view=aspnetcore-6.0#cp)
.

### Default configuration

By default the framework reads configuration from `appsettings.{ProjectName}.json` where `{ProjectName}` is the name of
the application or command project.

### Additional configurations

You can register additional configuration using extension method `AddConfiguration()` for `IContainer`.

