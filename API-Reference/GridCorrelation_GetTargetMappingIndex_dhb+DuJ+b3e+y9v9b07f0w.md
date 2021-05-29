#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridCorrelation](GridCorrelation.md 'BoSSS.Foundation.Grid.Classic.GridCorrelation')
## GridCorrelation.GetTargetMappingIndex(IPartitioning) Method
```csharp
public int[][] GetTargetMappingIndex(ilPSP.IPartitioning outputPartitioning);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridCorrelation_GetTargetMappingIndex(ilPSP_IPartitioning)_outputPartitioning'></a>
`outputPartitioning` [ilPSP.IPartitioning](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.IPartitioning 'ilPSP.IPartitioning')  
Partitioning of the new grid, resp the return array.  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
- 1st index: cell index in new grid, correlates with [outputPartitioning](GridCorrelation_GetTargetMappingIndex_dhb+DuJ+b3e+y9v9b07f0w.md#BoSSS_Foundation_Grid_Classic_GridCorrelation_GetTargetMappingIndex(ilPSP_IPartitioning)_outputPartitioning 'BoSSS.Foundation.Grid.Classic.GridCorrelation.GetTargetMappingIndex(ilPSP.IPartitioning).outputPartitioning').  
- 2nd index: enumeration over cells (in the old grid) which are combined in the new grid.   
  For cells with refinement, always one entry, for cells which are coarsened a greater number of entries.  
  If null, the cell is not changed.  
- content: Subdivision leaf index, correlates with 2nd index of [KrefS_SubdivLeaves](GridCorrelation_KrefS_SubdivLeaves.md 'BoSSS.Foundation.Grid.Classic.GridCorrelation.KrefS_SubdivLeaves'), can be used as an input to [GetSubdivBasisTransform(int, int, int)](GridCorrelation_GetSubdivBasisTransform_NsEPgMwfADp_kJGH7XdJYg.md 'BoSSS.Foundation.Grid.Classic.GridCorrelation.GetSubdivBasisTransform(int, int, int)').  
