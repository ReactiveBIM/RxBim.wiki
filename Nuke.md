# Build automation

The framework provides the automation tools for building and publishing plugin packages. The framework
uses [Nuke.Build](https://nuke.build/) to automate building and publishing process.

## Installation

Initialize a solution with `Nuke.Build`. Install the `RxBim.Nuke.Revit`(`dotnet add package RxBim.Nuke.Revit`) package
if you use Autodesk Revit or the `RxBim.Nuke.Autocad`(`dotnet add package RxBim.Nuke.Autocad`) package if you use
Autodesk Autocad. Update the `Build` class - the class should inherits the `RxBimBuild` class.

## Usage

The `RxBimBuild` class provides the pipeline of targets for building, signing and publishing packages. You run them
with `nuke <targetName>` command, e.g `nuke compile`.

### Targets for building

- Clean - cleans a solution directory - deletes `bin` and `obj` folders.
- Restore - restores all packages from Nuget.
- Compile - compiles a solution.
- GenerateProjectProps - generates properties for building packages.

### Targets for testing

- Test - runs all unit tests from a solution.
- IntegrationTests - runs all integration tests from a solution. Look more in [testing](Testing.md) section.

### Targets for publishing

- CopyOutput - copies binaries into CAD/BIM software plugins folder. Useful for fast debugging.
- BuildMsi - builds a MSI package via [WixToolset](https://wixtoolset.org/).
- BuildInnoExe - builds an EXE package via [InnoSetup](https://jrsoftware.org/isinfo.php).