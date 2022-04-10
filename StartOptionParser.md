## What is it?
A `StartOptionParser` parses the provided command line arguments into [StartOptions](https://github.com/lunardoggo/StartOptions/wiki/StartOption) and [StartOptionGroups](https://github.com/lunardoggo/StartOptions/wiki/StartOptionGroup). You don't have to use this class if you use the command-based or builder-based approach layed out in the project's [Readme.md file](https://github.com/lunardoggo/StartOptions/blob/main/README.md).

## Implementation
```csharp
public class StartOptionParser
```

### Constructors
```csharp
public StartOptionParser(StartOptionParserSettings settings, IEnumerable<StartOptionGroup> groups, IEnumerable<StartOption> grouplessOptions, HelpOption> helpOptions, bool validateNameConflics = true)

public StartOptionParser(IEnumerable<StartOptionGroup> groups, IEnumerable<StartOption> grouplessOptions, IEnumerable<HelpOption> helpOptions)
            : this(new StartOptionParserSettings(), groups, grouplessOptions, helpOptions)

public StartOptionParser(IEnumerable<StartOptionGroup> groups, IEnumerable<StartOption> grouplessOptions)
            : this(new StartOptionParserSettings(), groups, grouplessOptions, StartOptionParser.DefaultHelpOptions)

//Initializes the default help options
static StartOptionParser()
```

### Members
|Signature|Description|
|---|---|
|`public static readonly ImmutableArray<HelpOption> DefaultHelpOptions;`|Contains the default [HelpOptions](https://github.com/lunardoggo/StartOptions/wiki/HelpOption/) "help", "h" and "?"|

### Methods
|Signature|Description|
|---|---|
|`public ParsedStartOptions Parse(string[] args)`|parses the provided command line arguments into [StartOptions](https://github.com/lunardoggo/StartOptions/wiki/StartOption) and [StartOptionGroups](https://github.com/lunardoggo/StartOptions/wiki/StartOptionGroup)|
