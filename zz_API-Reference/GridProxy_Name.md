#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[GridProxy](GridProxy.md 'BoSSS.Foundation.IO.GridProxy')
## GridProxy.Name Property
See [IGrid.Name](https://docs.microsoft.com/en-us/dotnet/api/IGrid.Name 'IGrid.Name').  
```csharp
public string Name { get; set; }
```
#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Implements [Name](IDatabaseEntityInfo_T__Name.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;.Name')  
### Remarks
Note that writing to this property induces a call to  
[EnsureGridDataIsLoaded()](GridProxy_EnsureGridDataIsLoaded().md 'BoSSS.Foundation.IO.GridProxy.EnsureGridDataIsLoaded()'), while reading does not.  
