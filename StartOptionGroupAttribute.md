## What is it?
StartOptionGroupAttribute is an attribute you can use to decorate a constructor of an `IApplicationCommand` with in order to define a [StartOptionGroup](https://github.com/lunardoggo/StartOptions/wiki/StartOptionGroup) for your application. This attribute only is useful if you use the command-based approach in combination with a [CommandApplication](https://github.com/lunardoggo/StartOptions/wiki/CommandApplication).

## Implementation
```csharp
[AttributeUsage(AttributeTargets.Constructor, AllowMultiple = false, Inherited = true)]
public class StartOptionGroupAttribute : Attribute
```
### Constructor
```csharp
public StartOptionGroupAttribute(string longName, string shortName)
```

### Properties
|Sitnature|Description|Default|
|---|---|---|
|`public string Description { get; set; }`|Gets or sets the description of the StartOption|`String.Empty`|
|`public string ShortName { get; }`|Gets the short name of the StartOption|-|
|`public string LongName { get; }`|Gets the long name of the StartOption|-|

## Example
Note: `StartOption`s are only contained in the [StartOptionGroup](https://github.com/lunardoggo/StartOptions/wiki/StartOptionGroup) if [StartOptionGroup.IsGrouplessOption](https://github.com/lunardoggo/StartOptions/wiki/StartOptionAttribute) is set to `false`.

```csharp
public class BasicMockCommand : IApplicationCommand
{
    private readonly double firstNumber, secondNumber;
    private readonly CalculationOperation operation;
    private readonly bool verbose;

    [StartOptionGroup("calculate", "c", Description = "Executes a calculation")]
    public BasicMockCommand([StartOption("number1", "n1", Description = "First number of the calculation", Mandatory = true, ValueType = StartOptionValueType.Single, ParserType = typeof(DoubleOptionValueParser))]double firstNumber,
                            [StartOption("number2", "n2", Description = "Second number of the calculation", Mandatory = true, ValueType = StartOptionValueType.Single, ParserType = typeof(DoubleOptionValueParser))]double secondNumber,
                            [StartOption("operation", "o", Description = "Operation to execute", Mandatory = true, ValueType = StartOptionValueType.Single, ParserType = typeof(CalculationOperationValueParser))] CalculationOperation operation,
                            [StartOption("verbose", "vb", Description = "Enable verbose output", IsGrouplessOption = true)]bool verbose)
    {
        this.secondNumber = secondNumber;
        this.firstNumber = firstNumber;
        this.operation = operation;
        this.verbose = verbose;
    }

    ...

}
```