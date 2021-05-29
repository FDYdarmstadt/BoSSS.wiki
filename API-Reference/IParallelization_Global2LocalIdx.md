#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IParallelization](IParallelization.md 'BoSSS.Foundation.Grid.IParallelization')
## IParallelization.Global2LocalIdx Property
Conversion of global cell indices to local cell indices,   
i.e. the inverse of [GlobalIndicesExternalCells](IParallelization_GlobalIndicesExternalCells.md 'BoSSS.Foundation.Grid.IParallelization.GlobalIndicesExternalCells').   
 - keys: global indices of external/ghost cells   
 - values: local indices of external/ghost cells  
```csharp
System.Collections.Generic.Dictionary<long,int> Global2LocalIdx { get; }
```
#### Property Value
[System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')
