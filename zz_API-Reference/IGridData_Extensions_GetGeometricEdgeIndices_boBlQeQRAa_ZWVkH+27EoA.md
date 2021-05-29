#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IGridData_Extensions](IGridData_Extensions.md 'BoSSS.Foundation.Grid.IGridData_Extensions')
## IGridData_Extensions.GetGeometricEdgeIndices(IGridData, int) Method
Returns an enumeration of geometrical edge indices ([IGeometricalCellsData](IGeometricalCellsData.md 'BoSSS.Foundation.Grid.IGeometricalCellsData'))  
for a logical edge index [e](IGridData_Extensions_GetGeometricEdgeIndices_boBlQeQRAa_ZWVkH+27EoA.md#BoSSS_Foundation_Grid_IGridData_Extensions_GetGeometricEdgeIndices(BoSSS_Foundation_Grid_IGridData_int)_e 'BoSSS.Foundation.Grid.IGridData_Extensions.GetGeometricEdgeIndices(BoSSS.Foundation.Grid.IGridData, int).e').  
```csharp
public static System.Collections.Generic.IEnumerable<int> GetGeometricEdgeIndices(this BoSSS.Foundation.Grid.IGridData g, int e);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_GetGeometricEdgeIndices(BoSSS_Foundation_Grid_IGridData_int)_g'></a>
`g` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
The grid object.  
  
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_GetGeometricEdgeIndices(BoSSS_Foundation_Grid_IGridData_int)_e'></a>
`e` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
A logical edge index.  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
An enumeration of geometrical cell indices.  
