# UI integration

The most CAD/BIM software provides an access to the UI for adding custom menus, buttons and so on. The framework
provides the abstraction for that. You can easily add your own controls using the json configuration or the fluent API.

## Installation

Install a package for CAD/BIM software that you are using for. -Autodesk Autocad

- Autodesk Autocad - `dotnet add package RxBim.Application.Ribbon.Autocad`.
- Autodesk Revit - `dotnet add package RxBim.Application.Ribbon.Revit`.

## Usage

### JSON configuration

In plugin (application only) configuration add menu into a container:

```c#
public class Config : IApplicationConfiguration
{
    public void Configure(IContainer container)
    {
        container.AddRevitMenu();
    }
}
```

Modify the project `appsettings.*.json` configuration file:

```json
{
  "Ribbon": {
    "DisplayVersion": true,
    "VersionPrefix": "Version: ",
    "Tabs": [
      {
        "Name": "RxBim_Tab_FromConfig",
        "Panels": [
          {
            "Name": "RxBim_Panel_1",
            "Items": [
              {
                "Name": "Command1_Large_WithText",
                "CommandType": "RxBim.Application.Menu.Config.Revit.Sample.Commands.Cmd1",
                "HelpUrl": "https://github.com/ReactiveBIM/RxBim",
                "Text": "Command\n#1",
                "Description": "Description: This is command #1",
                "ToolTip": "Tooltip: I'm run command #1. Push me!",
                "LargeImage": "img\\num1_32.png"
              },
              {
                "LayoutElementType": "Separator"
              },
              {
                "Name": "Pulldown",
                "Text": "Pulldown",
                "LargeImage": "img\\command_32.png",
                "CommandButtonsList": [
                  {
                    "Name": "Command1_Pulldown",
                    "CommandType": "RxBim.Application.Menu.Config.Revit.Sample.Commands.Cmd1",
                    "HelpUrl": "https://github.com/ReactiveBIM/RxBim",
                    "Text": "Command\n#1",
                    "Description": "Description: This is command #1",
                    "ToolTip": "Tooltip: I'm run command #1. Push me!",
                    "LargeImage": "img\\num1_32.png"
                  },
                  {
                    "Name": "Command2_Pulldown",
                    "CommandType": "RxBim.Application.Menu.Config.Revit.Sample.Commands.Cmd2",
                    "HelpUrl": "https://github.com/ReactiveBIM/RxBim",
                    "Text": "Command\n#2",
                    "Description": "Description: This is command #2",
                    "ToolTip": "Tooltip: I'm run command #2. Push me!",
                    "LargeImage": "img\\num2_32.png"
                  },
                  {
                    "Name": "Command3_Pulldown",
                    "CommandType": "RxBim.Application.Menu.Config.Revit.Sample.Commands.Cmd3",
                    "HelpUrl": "https://www.autodesk.com/",
                    "Text": "Command\n#3",
                    "Description": "Description: This is command #3",
                    "ToolTip": "Tooltip: I'm run command #3. Push me!",
                    "LargeImage": "img\\num3_32.png"
                  }
                ]
              }
            ]
          },
          {
            "Name": "RxBim_Panel_2",
            "Items": [
              {
                "Items": [
                  {
                    "Name": "Command1_Stacked3",
                    "HelpUrl": "https://github.com/ReactiveBIM/RxBim",
                    "CommandType": "RxBim.Application.Menu.Config.Revit.Sample.Commands.Cmd1",
                    "Text": "Command #1",
                    "Description": "Description: This is command #1",
                    "ToolTip": "Tooltip: I'm run command #1. Push me!",
                    "SmallImage": "img\\num1_16.png"
                  },
                  {
                    "Name": "Command2_Stacked3",
                    "HelpUrl": "https://github.com/ReactiveBIM/RxBim",
                    "CommandType": "RxBim.Application.Menu.Config.Revit.Sample.Commands.Cmd2",
                    "Text": "Command #2",
                    "Description": "Description: This is command #2",
                    "ToolTip": "Tooltip: I'm run command #2. Push me!",
                    "SmallImage": "img\\num2_16.png"
                  },
                  {
                    "Name": "Command3_Stacked3",
                    "HelpUrl": "https://github.com/ReactiveBIM/RxBim",
                    "CommandType": "RxBim.Application.Menu.Config.Revit.Sample.Commands.Cmd3",
                    "Text": "Command #3",
                    "Description": "Description: This is command #3",
                    "ToolTip": "Tooltip: I'm run command #3. Push me!",
                    "SmallImage": "img\\num3_16.png"
                  }
                ]
              }
            ]
          }
        ]
      }
    ]
  }
}
```

### Fluent API

In plugin configuration add menu into a container:

```c#
public class Config : IApplicationConfiguration
{
    public void Configure(IContainer container)
    {
        container.AddRevitMenu(ribbon => ribbon
            .EnableDisplayVersion()
            .SetVersionPrefix("Version: ")
            .Tab(
                title: "RxBim_Tab_FromAction", 
                tab => tab
                    .Panel(
                        title: "RxBim_Panel_1",
                        panel => panel
                            .CommandButton(
                                name: "Command1_Large_WithText",
                                commandType: typeof(Cmd1),
                                builder: button => button
                                    .ToolTip("Tooltip: I'm run command #1. Push me!")
                                    .Text("Command\n#1")
                                    .Description("Description: This is command #1")
                                    .SmallImage(@"img\num1_16.png")
                                    .LargeImage(@"img\num1_32.png")
                                    .HelpUrl("https://github.com/ReactiveBIM/RxBim"))
                            .Separator()
                            .PullDownButton(
                                "Pulldown1",
                                pulldown => pulldown
                                    .CommandButton(
                                        "Command1_Pulldown1",
                                        typeof(Cmd1),
                                        button => button
                                            .ToolTip("Tooltip: I'm run command #1. Push me!")
                                            .Text("Command\n#1")
                                            .Description("Description: This is command #1")
                                            .LargeImage(@"img\num1_32.png")
                                            .HelpUrl("https://github.com/ReactiveBIM/RxBim"))
                                    .CommandButton(
                                        "Command2_Pulldown1",
                                        typeof(Cmd2),
                                        button => button
                                            .ToolTip("Tooltip: I'm run command #2. Push me!")
                                            .Text("Command\n#2")
                                            .Description("Description: This is command #2")
                                            .LargeImage(@"img\num2_32.bmp")
                                            .HelpUrl("https://github.com/ReactiveBIM/RxBim"))
                                    .LargeImage(@"img\command_32.ico")
                                    .Text("Pulldown\n#1"))
                            .StackedItems(items => items
                                .CommandButton(
                                    "Command1_Stacked1",
                                    typeof(Cmd1),
                                    button => button
                                        .ToolTip("Tooltip: I'm run command #1. Push me!")
                                        .Text("Command #1")
                                        .Description("Description: This is command #1")
                                        .SmallImage(@"img\num1_16.png")
                                        .HelpUrl("https://github.com/ReactiveBIM/RxBim"))
                                .CommandButton(
                                    "Command2_Stacked1",
                                    typeof(Cmd2),
                                    button => button
                                        .ToolTip("Tooltip: I'm run command #2. Push me!")
                                        .Text("Command #2")
                                        .Description("Description: This is command #2")
                                        .SmallImage(@"img\num2_16.bmp")
                                        .HelpUrl("https://github.com/ReactiveBIM/RxBim")))
                            .SlideOut()
                            .CommandButton(
                                "Command1_SlideOut",
                                typeof(Cmd1),
                                button => button
                                    .ToolTip("Tooltip: I'm run command #1. Push me!")
                                    .Text("Command\n#1")
                                    .Description("Description: This is command #1")
                                    .LargeImage(@"img\num1_32.png")))),
            Assembly.GetExecutingAssembly());
    }
}

```

Both variants above are equivalent, you can use either of them.

### Command ribbon parameters via attribute

Additionally, the framework provides a short writing of the ribbon parameters code for the command using the attribute:
```c#
[RxBimCommand(
    ToolTip = "Tooltip: I'm run command #1. Push me!", 
    Text = "Command\n#1", 
    Description = "Description: This is command #1", 
    LargeImage = @"img\num1_32.png",
    SmallImage = @"img\num1_16.png",
    HelpUrl = "https://github.com/ReactiveBIM/RxBim")]
public class Cmd1 : RxBimCommand

...

// in configuration class
panel.CommandButton<Cmd1>("Command1_Large_WithText")

```

The priority of ribbon parameters in the configuration is higher than in the attribute.