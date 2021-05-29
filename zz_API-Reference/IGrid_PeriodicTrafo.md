#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IGrid](IGrid.md 'BoSSS.Foundation.Grid.IGrid')
## IGrid.PeriodicTrafo Property
list of transformations which describe how some edges should be transformed to other edges;  
```csharp
System.Collections.Generic.IList<BoSSS.Platform.LinAlg.AffineTrafo> PeriodicTrafo { get; }
```
#### Property Value
[System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[BoSSS.Platform.LinAlg.AffineTrafo](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Platform.LinAlg.AffineTrafo 'BoSSS.Platform.LinAlg.AffineTrafo')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')
### Remarks
indices into this list are edge tags ([EdgeTags](IGeometricalEdgeData_EdgeTags.md 'BoSSS.Foundation.Grid.IGeometricalEdgeData.EdgeTags') minus [FIRST_PERIODIC_BC_TAG](GridCommons_FIRST_PERIODIC_BC_TAG.md 'BoSSS.Foundation.Grid.Classic.GridCommons.FIRST_PERIODIC_BC_TAG'))  
