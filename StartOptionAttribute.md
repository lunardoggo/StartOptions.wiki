## What is it?
StartOptionAttribute is an attribute you can use to decorate constructor parameters with in order to define a `StartOption` for your application. This attribute only is useful if you use the command-based approach in combination with a [CommandApplication](https://github.com/lunardoggo/StartOptions/wiki/CommandApplication). With this attribute you can only create start options associated with a [StartOptionGroup](https://github.com/lunardoggo/StartOptions/wiki/StartOptionGroup).

## Implementation
```csharp
[AttributeUsage(AttributeTargets.Parameter, AllowMultiple = false, Inherited = true)]
public class StartOptionAttribute : Attribute
```
### Constructor
```csharp
public StartOptionAttribute(string longName, string shortName)
```

### Properties
|Sitnature|Description|Default|
|---|---|---|
|`public StartOptionValueType ValueType { get; set; }`|Gets or sets the type of the StartOption (Switch, Single, Multiple)|Switch|
|`public string Description { get; set; }`|Gets or sets the description of the StartOption|`String.Empty`|
|`public Type ParserType { get; set; }`|Gets or sets the type of IStartOptionValueParser the StartOption should use|`null`|
|`public bool Mandatory { get; set; }`|Gets or sets whether this StartOption has to be set or not|`false`|
|`public string ShortName { get; }`|Gets the short name of the StartOption|-|
|`public string LongName { get; }`|Gets the long name of the StartOption|-|


## Example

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
                            [GrouplessStartOptionAttribute("verbose", "vb", Description = "Enable verbose output")]bool verbose)
    {
        this.secondNumber = secondNumber;
        this.firstNumber = firstNumber;
        this.operation = operation;
        this.verbose = verbose;
    }

    ...

}
```