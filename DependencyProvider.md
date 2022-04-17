## What is it?
`IDependencyProvider` provides a common interface for injecting dependencies into constructor parameters of [IApplicationCommands](https://github.com/lunardoggo/StartOptions/wiki/IApplicationCommand) that aren't decorated with a [StartOptionAttribute](https://github.com/lunardoggo/StartOptions/wiki/StartOptionAttribute).

## Implementation
```csharp
public interface IDependencyProvider
```

### Methods
|Signature|Description|
|---|---|
|`public object GetDependency(Type type)`|Returns the dependency of the provided type|
|`public T GetDependency<T>()`|Returns the dependency of the provided generic type|

The library already ships with the implementation for you to use, called `SimpleDependencyProvider`. The implementation is implemented like so:

```csharp
public class SimpleDependencyProvider : IDependencyProvider
{
  //If you want an exception to be thrown in the case that a dependency can't be resolved, use throwExceptionIfDependencyNotFound = true
  public SimpleDependencyProvider(bool throwExceptionIfDependencyNotFound) {...}
  //Add dependencies to the cache with this method; each type <T> can only be registered once!
  public void AddSingleton<T>(T value) {...}

  public T GetDependency<T>() {...}
  public object GetDependency(Type type) {...}

}
```