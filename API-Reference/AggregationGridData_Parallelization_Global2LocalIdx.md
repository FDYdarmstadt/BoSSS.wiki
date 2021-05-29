#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Aggregation](BoSSS_Foundation_Grid_Aggregation.md 'BoSSS.Foundation.Grid.Aggregation').[AggregationGridData](AggregationGridData.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData').[Parallelization](AggregationGridData_Parallelization.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.Parallelization')
## AggregationGridData.Parallelization.Global2LocalIdx Property
Conversion of global cell indices to local cell indices,   
i.e. the inverse of [GlobalIndicesExternalCells](AggregationGridData_Parallelization_GlobalIndicesExternalCells.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.Parallelization.GlobalIndicesExternalCells').   
 - keys: global indices of external/ghost cells   
 - values: local indices of external/ghost cells  
```csharp
public System.Collections.Generic.Dictionary<long,int> Global2LocalIdx { get; set; }
```
#### Property Value
[System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')

Implements [Global2LocalIdx](IParallelization_Global2LocalIdx.md 'BoSSS.Foundation.Grid.IParallelization.Global2LocalIdx')  
