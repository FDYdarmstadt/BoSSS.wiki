#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IGridData_Extensions](IGridData_Extensions.md 'BoSSS.Foundation.Grid.IGridData_Extensions')
## IGridData_Extensions.GetGeometricCellIndices(IGridData, Chunk) Method
Returns an enumeration of geometrical cell indices ([IGeometricalCellsData](IGeometricalCellsData.md 'BoSSS.Foundation.Grid.IGeometricalCellsData'))  
for a range [C](IGridData_Extensions_GetGeometricCellIndices_2kQMh9h9upB6ZCWTxiaCAA.md#BoSSS_Foundation_Grid_IGridData_Extensions_GetGeometricCellIndices(BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Grid_Chunk)_C 'BoSSS.Foundation.Grid.IGridData_Extensions.GetGeometricCellIndices(BoSSS.Foundation.Grid.IGridData, BoSSS.Foundation.Grid.Chunk).C') of logical cell indices.  
```csharp
public static System.Collections.Generic.IEnumerable<int> GetGeometricCellIndices(this BoSSS.Foundation.Grid.IGridData g, BoSSS.Foundation.Grid.Chunk C);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_GetGeometricCellIndices(BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Grid_Chunk)_g'></a>
`g` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
The grid object.  
  
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_GetGeometricCellIndices(BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Grid_Chunk)_C'></a>
`C` [Chunk](Chunk.md 'BoSSS.Foundation.Grid.Chunk')  
A range of logical cell indices.  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
An enumeration of geometrical cell indices.  
