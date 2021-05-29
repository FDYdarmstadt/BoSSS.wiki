#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[GridProxy](GridProxy.md 'BoSSS.Foundation.IO.GridProxy')
## GridProxy.WriteTime Property
See [IGrid.WriteTime](https://docs.microsoft.com/en-us/dotnet/api/IGrid.WriteTime 'IGrid.WriteTime').  
```csharp
public System.DateTime WriteTime { get; set; }
```
#### Property Value
[System.DateTime](https://docs.microsoft.com/en-us/dotnet/api/System.DateTime 'System.DateTime')

Implements [WriteTime](IDatabaseEntityInfo_T__WriteTime.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;.WriteTime')  
### Remarks
Note that writing to this property induces a call to  
[EnsureGridDataIsLoaded()](GridProxy_EnsureGridDataIsLoaded().md 'BoSSS.Foundation.IO.GridProxy.EnsureGridDataIsLoaded()'), while reading does not.  
