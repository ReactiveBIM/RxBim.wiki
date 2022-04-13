# UI integration

The most CAD/BIM software provides an access to the UI for adding custom menus, buttons and so on. The framework
provides the abstraction for that. You can easily add your own controls using the json configuration or the fluent API.

## Installation

Install a package for CAD/BIM software that you are using for. -Autodesk Autocad

- Autodesk Autocad - `dotnet add package RxBim.Application.Ribbon.Autocad`.
- Autodesk Revit - `dotnet add package RxBim.Application.Ribbon.Revit`.

## Usage

### JSON configuration

In plugin configuration add menu into a container:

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
    "AddVersionToCommandTooltip": true,
    "CommandTooltipVersionHeader": "Version: ",
    "Tabs": [
      {
        "Name": "RxBim_Tab_FromConfig",
        "Panels": [
          {
            "Name": "RxBim_Panel_1",
            "Elements": [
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
                    "HelpUrl": "https://www.google.com/",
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
            "Elements": [
              {
                "StackedButtons": [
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
                    "HelpUrl": "https://www.google.com/",
                    "CommandType": "RxBim.Application.Menu.Config.Revit.Sample.Commands.Cmd2",
                    "Text": "Command #2",
                    "Description": "Description: This is command #2",
                    "ToolTip": "Tooltip: I'm run command #2. Push me!",
                    "SmallImage": "img\\num2_16.png"
                  },
                  {
                    "Name": "Command3_Stacked3",
                    "HelpUrl": "https://www.google.com/",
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
            .SetAddVersionToCommandTooltip(true)
            .SetCommandTooltipVersionHeader("Version: ")
            .AddTab("RxBim_Tab_FromAction")
            .AddPanel("RxBim_Panel_1")
            .AddCommandButton(
                "Command1_Large_WithText",
                typeof(Cmd1),
                button => button
                    .SetToolTip("Tooltip: I'm run command #1. Push me!")
                    .SetText("Command\n#1")
                    .SetDescription("Description: This is command #1")
                    .SetLargeImage(@"img\num1_32.png")
                    .SetHelpUrl("https://github.com/ReactiveBIM/RxBim"))
            .AddSeparator()
            .AddPullDownButton(
                "Pulldown1",
                pulldown => pulldown
                    .AddCommandButton(
                        "Command1_Pulldown1",
                        typeof(Cmd1),
                        button => button
                            .SetToolTip("Tooltip: I'm run command #1. Push me!")
                            .SetText("Command\n#1")
                            .SetDescription("Description: This is command #1")
                            .SetLargeImage(@"img\num1_32.png")
                            .SetHelpUrl("https://github.com/ReactiveBIM/RxBim"))
                    .AddCommandButton(
                        "Command2_Pulldown1",
                        typeof(Cmd2),
                        button => button
                            .SetToolTip("Tooltip: I'm run command #2. Push me!")
                            .SetText("Command\n#2")
                            .SetDescription("Description: This is command #2")
                            .SetLargeImage(@"img\num2_32.png")
                            .SetHelpUrl("https://www.google.com/"))
                    .AddCommandButton(
                        "Command3_Pulldown1",
                        typeof(Cmd3),
                        button => button
                            .SetToolTip("Tooltip: I'm run command #3. Push me!")
                            .SetText("Command\n#3")
                            .SetDescription("Description: This is command #3")
                            .SetLargeImage(@"img\num3_32.png")
                            .SetHelpUrl("https://www.autodesk.com/"))
                    .SetLargeImage(@"img\command_32.png")
                    .SetText("Pulldown\n#1"))
            .AddPanel("RxBim_Panel_2")
            .AddStackedItems(items => items
                .AddCommandButton(
                    "Command1_Stacked1",
                    typeof(Cmd1),
                    button => button
                        .SetToolTip("Tooltip: I'm run command #1. Push me!")
                        .SetText("Command #1")
                        .SetDescription("Description: This is command #1")
                        .SetSmallImage(@"img\num1_16.png")
                        .SetHelpUrl("https://github.com/ReactiveBIM/RxBim"))
                .AddCommandButton(
                    "Command2_Stacked1",
                    typeof(Cmd2),
                    button => button
                        .SetToolTip("Tooltip: I'm run command #2. Push me!")
                        .SetText("Command #2")
                        .SetDescription("Description: This is command #2")
                        .SetSmallImage(@"img\num2_16.png")
                        .SetHelpUrl("https://www.google.com/"))
                .AddCommandButton(
                    "Command3_Stacked1",
                    typeof(Cmd3),
                    button => button
                        .SetToolTip("Tooltip: I'm run command #3. Push me!")
                        .SetText("Command #3")
                        .SetDescription("Description: This is command #3")
                        .SetSmallImage(@"img\num3_16.png")
                        .SetHelpUrl("https://www.autodesk.com/")));
    }
}

```

Both variants above are equivalent, you can use either of them.