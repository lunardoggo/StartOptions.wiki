## What is it?
`IHelpPagePrinter` provides a common interface for printing help pages for your application if your user used a [HelpOption](https://github.com/lunardoggo/StartOptions/wiki/HelpOptions) in the provided command line arguments.

## Implementation
```csharp
public interface IHelpPagePrinter
```

### Methods
|Signature|Description|
|---|---|
|`public void Print(StartOptionParserSettings settings, IEnumerable<HelpOption> helpOptions, IEnumerable<StartOptionGroup> groups, IEnumerable<StartOption> grouplessOptions)`|Prints the help page. The output of the page depends on the implementation|

The library already ships with an implementation for you to use called `ConsoleHelpPrinter` that prints the help page to the console.