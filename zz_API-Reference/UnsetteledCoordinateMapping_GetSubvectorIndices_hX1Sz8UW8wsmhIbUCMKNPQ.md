#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[UnsetteledCoordinateMapping](UnsetteledCoordinateMapping.md 'BoSSS.Foundation.UnsetteledCoordinateMapping')
## UnsetteledCoordinateMapping.GetSubvectorIndices(SubGrid, bool, int[]) Method
returns global unique indices which correlate to a certain sub-set of this mappings's basis ([BasisS](UnsetteledCoordinateMapping_BasisS.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.BasisS')),  
and to cells in a certain sub-grid ([sgrd](UnsetteledCoordinateMapping_GetSubvectorIndices_hX1Sz8UW8wsmhIbUCMKNPQ.md#BoSSS_Foundation_UnsetteledCoordinateMapping_GetSubvectorIndices(BoSSS_Foundation_Grid_SubGrid_bool_int__)_sgrd 'BoSSS.Foundation.UnsetteledCoordinateMapping.GetSubvectorIndices(BoSSS.Foundation.Grid.SubGrid, bool, int[]).sgrd')).  
```csharp
public long[] GetSubvectorIndices(BoSSS.Foundation.Grid.SubGrid sgrd, bool lo, int[] Fields);
```
#### Parameters
<a name='BoSSS_Foundation_UnsetteledCoordinateMapping_GetSubvectorIndices(BoSSS_Foundation_Grid_SubGrid_bool_int__)_sgrd'></a>
`sgrd` [SubGrid](SubGrid.md 'BoSSS.Foundation.Grid.SubGrid')  
  
<a name='BoSSS_Foundation_UnsetteledCoordinateMapping_GetSubvectorIndices(BoSSS_Foundation_Grid_SubGrid_bool_int__)_lo'></a>
`lo` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Inclusion of unused indices:  
 - true: all indices up to [MaximalLength](Basis_MaximalLength.md 'BoSSS.Foundation.Basis.MaximalLength')  
 - false: only occupied entries, up to [GetLength(int)](Basis_GetLength_YZhrhhKz8oq0QdlpCQa1DQ.md 'BoSSS.Foundation.Basis.GetLength(int)')
  
<a name='BoSSS_Foundation_UnsetteledCoordinateMapping_GetSubvectorIndices(BoSSS_Foundation_Grid_SubGrid_bool_int__)_Fields'></a>
`Fields` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
indices into [BasisS](UnsetteledCoordinateMapping_BasisS.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.BasisS')
  
#### Returns
[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
a list of global (over all MPI processes) unique indices.
