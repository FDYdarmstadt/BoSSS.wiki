#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IGridData_Extensions](IGridData_Extensions.md 'BoSSS.Foundation.Grid.IGridData_Extensions')
## IGridData_Extensions.GetGeometricEdgeIndices(IGridData, Chunk) Method
Returns an enumeration of geometrical edge indices ([IGeometricalEdgeData](IGeometricalEdgeData.md 'BoSSS.Foundation.Grid.IGeometricalEdgeData'))  
for a range [C](IGridData_Extensions_GetGeometricEdgeIndices_FKFyjNR9QJBj2OzFluj0MA.md#BoSSS_Foundation_Grid_IGridData_Extensions_GetGeometricEdgeIndices(BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Grid_Chunk)_C 'BoSSS.Foundation.Grid.IGridData_Extensions.GetGeometricEdgeIndices(BoSSS.Foundation.Grid.IGridData, BoSSS.Foundation.Grid.Chunk).C') of logical edge indices.  
```csharp
public static System.Collections.Generic.IEnumerable<int> GetGeometricEdgeIndices(this BoSSS.Foundation.Grid.IGridData g, BoSSS.Foundation.Grid.Chunk C);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_GetGeometricEdgeIndices(BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Grid_Chunk)_g'></a>
`g` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
The grid object.  
  
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_GetGeometricEdgeIndices(BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Grid_Chunk)_C'></a>
`C` [Chunk](Chunk.md 'BoSSS.Foundation.Grid.Chunk')  
A range of logical edge indices.  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
An enumeration of geometrical cell indices.  
