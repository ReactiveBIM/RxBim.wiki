ReactiveBIM framework allows you easy way for starting developing in your CAD/BIM software. You should make a few steps:

#### Create a new solution

Create a new empty solution via `dotnet new sln` command.

#### Initialize Build project

The framework provides [targets pack](Nuke.md) for [Nuke.Build](https://github.com/nuke-build/nuke). Initialize solution
via `nuke` command. Install `RxBim.Nuke.Revit` or `RxBim.Nuke.Autocad` package
(depend on which CAD/BIM you are using): `dotnet add package RxBim.Nuke.Revit`.

#### Install templates

The framework provides project [templates](https://github.com/ReactiveBIM/RxBim/wiki/Templates) for creating external applications and commands for CAD/BIM
software. Install template pack package: `dotnet new --install RxBim.Templates`.

#### Create new project

Create a new project for external application or command. Depending on which CAD/BIM you are using you can choose one
of:

- Application project for Revit use: `dotnet new rvtapp`
- Command project for Revit use: `dotnet new rvtcmd`
- Application project for Autocad use: `dotnet new acadapp`
- Command project for Autocad use: `dotnet new acadcmd`

## Manual bootstrapping

If you want bootstrap your project manually look at special [topic](https://github.com/ReactiveBIM/RxBim/wiki/Manual-bootstraping).

## Whats next

Read more about:

- [Dependency injection](https://github.com/ReactiveBIM/RxBim/wiki/Dependecy-injection)
- How you can [configure](https://github.com/ReactiveBIM/RxBim/wiki/Configuration) you application or command
- Adding [logs](https://github.com/ReactiveBIM/RxBim/wiki/Logs)
- [Testing](https://github.com/ReactiveBIM/RxBim/wiki/Testing)
- Integrating into [UI](https://github.com/ReactiveBIM/RxBim/wiki/UI-integration) of CAD/BIM software
- Using [transactions](https://github.com/ReactiveBIM/RxBim/wiki/Transactions)
- Using [additional services and helpers](https://github.com/ReactiveBIM/RxBim/wiki/Tools) for your CAD/BIM software
- [Build automation](https://github.com/ReactiveBIM/RxBim/wiki/Nuke) utilities