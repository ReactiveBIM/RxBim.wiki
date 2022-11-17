# Testing

The framework provides an API for running integration tests for Autodesk Revit. The framework uses the
[RevitTestFramework](https://github.com/DynamoDS/RevitTestFramework) for running integration tests.

## Usage

### Test project

Create a new [NUnit](https://nunit.org/) test project: `dotnet new nunit -f net472`. Install additional packages:

- RevitTestFramework - `dotnet add package RevitTestFramework`.
- RxBim.Di.SimpleInjector - `dotnet add package RxBim.Di.SimpleInjector` (or any implementation `IContainer`).
- RxBim.Di.Testing.Revit - `dotnet add package RxBim.Di.Testing.Revit`.

Create a test Revit model, e.g. `model.rvt`, and put it in the test project. Setup the project to copy the model in
output directory:

```xml

<ItemGroup>
    <Content Include="model.rvt">
        <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
    </Content>
</ItemGroup>
```

Write tests using `RevitTestFramework`. You can setup a DI container with mocked configuration
using `TestDiConfigurator` class:

```c#
[TestFixture]
public class Tests
{
    private IContainer _container;

    [SetUp]
    public void Setup()
    {
        var testingDiConfigurator = new TestingDiConfigurator(RevitTestExecutive.CommandData);
        testingDiConfigurator.Configure(
            Assembly
                .GetExecutingAssembly()); // if you are using mocked configuration from current tests assembly.
        // You should understand that you must add all dependencies
        // in the test configuration

        /*
         or use:
         testingDiConfigurator.Configure(typeof(ITestService).Assembly);
         if you are using real configuration from the application.
         */

        _container = testingDiConfigurator.Container;
    }

    [Test]
    [TestModel("./model.rvt")]
    public void CommentShouldBeSetAndNotThrowsException()
    {
        var testService = _container.GetService<ITestService>();
        var element = new FilteredElementCollector(_container.GetService<Document>())
            .WhereElementIsNotElementType()
            .OfClass(typeof(Wall))
            .FirstOrDefault();
        Assert.NotNull(element, "element != null");
        Assert.DoesNotThrow(() => testService.SetComment(element));

        var comment = element.get_Parameter(BuiltInParameter.ALL_MODEL_TYPE_COMMENTS)
            .AsValueString();
        Assert.NotNull(comment, "comment != null");
        Assert.IsNotEmpty(comment);
    }
}
```

### Running tests

The framework provides the wrapper for `RevitTestFrameworkConsole` for Nuke.Build. The wrapper installs
with `RxBim.Nuke.Revit` package. Example usage:

```c#
using RxBim.Nuke.Revit;

...

RevitTestTasks.RevitTest(settings => settings
                .SetRevit("path to revit.exe")
                .SetResults(results)
                .SetDir(outputDirectory)
                .SetProcessWorkingDirectory(outputDirectory)
                .EnableContinuous()
                .SetAssembly(assemblyPath));
```

### Reading the result

The framework provides the `ResultConverter` class for the result of `RevitTestFrameworkConsole` xml file to the console
output and HTML. Usage:

```c#
using RxBim.Nuke.Revit.TestHelpers;

...

 await new ResultConverter()
                .Convert(rtfResultPath, convertedResultPath);
```