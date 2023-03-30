## Build automation

The framework provides the automation tools for building and publishing plugin packages. The framework
uses [Nuke.Build](https://nuke.build/) to automate building and publishing process.

## Installation

Initialize a solution with `Nuke.Build`. Install the `RxBim.Nuke.Revit`(`dotnet add package RxBim.Nuke.Revit`) package
if you use Autodesk Revit or the `RxBim.Nuke.Autocad`(`dotnet add package RxBim.Nuke.Autocad`) package if you use
Autodesk Autocad. Update the `Build` class - the class should inherits `RevitRxBimBuild` or `AutocadRxBimBuild` class.

## Usage

`RevitRxBimBuild` or `AutocadRxBimBuild` class provides the pipeline of targets for building, signing and publishing packages. You run them
with `nuke <targetName>` command, e.g `nuke compile`.

### Targets for building

- Clean - cleans a solution directory - deletes `bin` and `obj` folders.
- Restore - restores all packages from Nuget.
- Compile - compiles a solution.
- GenerateProjectProps - generates properties for building packages.

### Targets for testing

- Test - runs all unit tests from a solution.
- (in future) IntegrationTests - runs all integration tests from a solution. Look more in [testing](https://github.com/ReactiveBIM/RxBim/wiki/Testing) section.

### Targets for publishing

- CopyOutput - copies binaries into CAD/BIM software plugins folder. Useful for fast debugging.
- BuildMsi - builds a MSI package via [WixToolset](https://wixtoolset.org/).
- BuildInnoExe - builds an EXE package via [InnoSetup](https://jrsoftware.org/isinfo.php).

In Release configuration `BuildMsi` and `BuildInnoExe` targets sign assembly (and `.exe` file for `BuildInnoExe`).

## Additional build options

### Install package file options

The framework supports the following properties to the project file:

- InstallFilePrefix - adds a prefix to the file name of the installation package.
- ProductVersion - adds a prefix to the version in the file name of the installation package.
- SetupIcon - sets the icon to the installation package.
- UninstallIcon - sets the icon for the delete file and the row in the Windows application list.

### Load additional applications

The framework supports loading several additional `RxBimApplication` along with the main `RxBimApplication` by adding them to the package manifest file.

For this, add the `ProjectsAddingToManifest` property to the project file with project names via `,` or use the `AddAllAppToManifest` property to add all the `RxBimApplication` added depending on the main project.