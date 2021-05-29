#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons')
## GridCommons.PeriodicTrafo Property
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
[EdgeTags](GridData_EdgeData_EdgeTags.md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData.EdgeTags') minus  
[FIRST_PERIODIC_BC_TAG](GridCommons_FIRST_PERIODIC_BC_TAG.md 'BoSSS.Foundation.Grid.Classic.GridCommons.FIRST_PERIODIC_BC_TAG')
