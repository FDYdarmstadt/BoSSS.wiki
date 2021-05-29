#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Aggregation](BoSSS_Foundation_Grid_Aggregation.md 'BoSSS.Foundation.Grid.Aggregation').[AggregationGrid](AggregationGrid.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid')
## AggregationGrid.PeriodicTrafo Property
list of transformations which describe how some edges should be  
transformed to other edges;  
```csharp
public System.Collections.Generic.IList<BoSSS.Platform.LinAlg.AffineTrafo> PeriodicTrafo { get; }
```
#### Property Value
[System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[BoSSS.Platform.LinAlg.AffineTrafo](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Platform.LinAlg.AffineTrafo 'BoSSS.Platform.LinAlg.AffineTrafo')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')

Implements [PeriodicTrafo](IGrid_PeriodicTrafo.md 'BoSSS.Foundation.Grid.IGrid.PeriodicTrafo')  
### Remarks
indices into this list are the  
[GridData.EdgeData.EdgeTags](https://docs.microsoft.com/en-us/dotnet/api/GridData.EdgeData.EdgeTags 'GridData.EdgeData.EdgeTags') minus  
[FIRST_PERIODIC_BC_TAG](https://docs.microsoft.com/en-us/dotnet/api/FIRST_PERIODIC_BC_TAG 'FIRST_PERIODIC_BC_TAG')
