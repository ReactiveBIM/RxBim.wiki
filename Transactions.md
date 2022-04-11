# Transactions

The framework provides a transaction functionality. This feature gives a developer the opportunity to write less code.
Today the transactions functionality available for Autodesk Revit and Autodesk Autocad.

## Installation

Install the transactions package for Autodesk Revit or Autodesk Autocad:
`dotnet add package RxBim.Transactions.Revit` or `dotnet add package RxBim.Transactions.Autocad`. In a plugin
configuration setup a container:

```c#
public class TestConfig : ICommandConfiguration
{
    public void Configure(IContainer container)
    {
        container.AddTransactions();
    }
}
```

## Usage

Mark a method that should runs in transaction via `[Transactional]` attribute. The attribute has the `TransactionName`
parameter to setup a transaction name, if you don't set this parameter the name of transaction will be equal to a method
name which marked as transactional. Look at example for Autodesk Revit:

```c#
public class TestService : ITestService
{
    [Transactional(TransactionName = "Test")]
    public void SetComment(Element element)
    {
        var parameter = element.get_Parameter(BuiltInParameter.ALL_MODEL_INSTANCE_COMMENTS);
        parameter?.Set("blah-blah-blah");
    }
}
```

## Requirements

Methods marked as transactional must be `public virtual` if your class doesn't implement any interface, or methods can
be `non virtural` if they implemented from interface.

## Appendix (what's really happens)

The framework uses the [Castle project](http://www.castleproject.org/projects/dynamicproxy/) to generates transactions.
A container wraps requested class to a proxy class if find any `[Transactional]` method in and this class respond to
all [Requirements](#requirements). So the example above will be equal to:

```c#
public class TestService : ITestService
{
    private Document _doc;
    
    public TestService(Document doc)
    {
        _doc = doc;
    }
    
    public void SetComment(Element element)
    {
        using var t = new Transaction(_doc);
        try
        {
            t.Start("Test");
            
            var parameter = element.get_Parameter(BuiltInParameter.ALL_MODEL_INSTANCE_COMMENTS);
            parameter?.Set("blah-blah-blah");
            
            t.Commit();
        }
        catch 
        {
            t.Rollback();
            throw;
        }
    }
}
```
