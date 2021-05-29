#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IGridData_Extensions](IGridData_Extensions.md 'BoSSS.Foundation.Grid.IGridData_Extensions')
## IGridData_Extensions.GetGeometricCellIndices(IGridData, int) Method
Returns an enumeration of geometrical cell indices ([IGeometricalCellsData](IGeometricalCellsData.md 'BoSSS.Foundation.Grid.IGeometricalCellsData'))  
for a logical cell index [j](IGridData_Extensions_GetGeometricCellIndices_rZBakEDbSujY2o33VOr1qQ.md#BoSSS_Foundation_Grid_IGridData_Extensions_GetGeometricCellIndices(BoSSS_Foundation_Grid_IGridData_int)_j 'BoSSS.Foundation.Grid.IGridData_Extensions.GetGeometricCellIndices(BoSSS.Foundation.Grid.IGridData, int).j').  
```csharp
public static System.Collections.Generic.IEnumerable<int> GetGeometricCellIndices(this BoSSS.Foundation.Grid.IGridData g, int j);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_GetGeometricCellIndices(BoSSS_Foundation_Grid_IGridData_int)_g'></a>
`g` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
The grid object.  
  
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_GetGeometricCellIndices(BoSSS_Foundation_Grid_IGridData_int)_j'></a>
`j` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
A logical cell index.  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
An enumeration of geometrical cell indices.  
