## What is it?
GrouplessStartOptionReferenceAttribute is an attribute you can use to decorate constructor parameters with in order to reference a groupless `StartOption` from another command constructor for your application. This attribute only is useful if you use the command-based approach in combination with a [CommandApplication](https://github.com/lunardoggo/StartOptions/wiki/CommandApplication). Make sure that you already defined a parameter on another constructor using the [GrouplessStartOptionAttribute](https://github.com/lunardoggo/StartOptions/wiki/GrouplessStartOptionAttribute) before using this attribute on constructor parameters.

## Implementation
```csharp
[AttributeUsage(AttributeTargets.Parameter, AllowMultiple = false)]
public class GrouplessStartOptionReferenceAttribute : Attribute
```
### Constructor
```csharp
public GrouplessStartOptionReferenceAttribute(string associatedLongName)
```

### Properties
|Sitnature|Description|Default|
|---|---|---|
|`public string AssociatedLongName { get; }`|Returns the long name of the referenced StartOption|`null`|

## Example

```csharp
public class GrouplessOptionReferenceCommand : IApplicationCommand
{
        [StartOptionGroup("group", "grp")]
        public GrouplessOptionReferenceCommand([StartOption("option", "opt")] bool option,
                                               [GrouplessStartOptionReference("verbose")] bool verbose)
        {
            this.Verbose = verbose;
        }

    ...
}
```