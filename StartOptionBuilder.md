## What is it?
A `StartOptionBuilder` is used to create instances of the [StartOption](https://github.com/lunardoggo/StartOptions/wiki/StartOption) class.

## Implementation
```csharp
public class StartOptionBuilder : AbstractOptionBuilder<StartOption>
```

### Constructor
```csharp
public StartOptionBuilder(string longName, string shortName)
```
Initializes the builder with the most basic properties of a `StartOption`: its long and short name

### Methods
|Signature|Description|
|---|---|
|`public StartOptionBuilder SetValueParser(IStartOptionValueParser)`|Sets the type of value parser to be used for values assigned to the `StartOption` ([List of predefined value parsers](https://github.com/lunardoggo/StartOptions/wiki/IStartOptionValueParser))|
|`public StartOptionBuilder SetValueType(StartOptionValueType)`|Sets, whether the `StartOption` can have values or not. Possible values: `Switch`, `Single`, `Multiple`; if not set otherwise, it will automatically default to `Switch`|
|`public StartOptionBuilder SetDescription(string)`|Sets the description of the `StartOption` to be displayed on the help page|
|`public StartOptionBuilder SetRequired(bool)`|Sets whether the `StartOption` is required to be set. If the option is inside a `StartOptionGroup`, the required flag will only come into effect, if the `StartOptionGroup` is selected by the user|
|`public override StartOption Build()`|Creates a new instance of `StartOption` with the previously set parameters|

## Examples
**Most basic:**
```csharp
StartOption option = new StartOptionBuilder("option", "o").Build();
```

**Single int value:**
```csharp
StartOption option = new StartOptionBuilder("option", "o").SetValueType(StartOptionValueType.Single)
                             .SetValueParser(new Int32OptionValueParser()).Build();
```

**Custom description and required:**
```csharp
StartOption option = new StartOptionBuilder("option", "o").SetDescription("Custom description for required option")
                             .SetRequired().Build();
```

**All set:**
```csharp
StartOption option = new StartOptionBuilder("option", "o").SetValueType(StartOptionValueType.Single)
                             .SetValueParser(new Int32OptionValueParser()).SetDescription("This option uses all builder methods!")
                             .SetRequired().Build();
```
