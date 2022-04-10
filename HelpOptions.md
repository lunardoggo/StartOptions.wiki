## What is it?
A `HelpOption` is similar to a groupless [StartOption](https://github.com/lunardoggo/StartOptions/wiki/StartOption). The user provides `HelpOption`s like ordinary `StartOption`s, but rather than using the options to provide the application with values, they are used to display the help page for your application.

## Implementation
```csharp
public class HelpOption : IClonable<HelpOption>
```

### Constructor
```csharp
public HelpOption(string name, bool isShortName)
```

### Properties
|Signature|Description|
|---|---|
|`public bool IsShortName { get; }`|Gets whether the name of the `HelpOption` is a long or short option name|
|`public string Name { get; }`|Gets the name of the `HelpOption`|

### Methods
|Signature|Description|
|---|---|
|public HelpOption Clone()`|Creates an identical clone of the `HelpOption`|