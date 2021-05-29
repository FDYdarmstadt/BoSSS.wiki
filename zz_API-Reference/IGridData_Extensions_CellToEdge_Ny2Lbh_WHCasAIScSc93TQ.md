#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IGridData_Extensions](IGridData_Extensions.md 'BoSSS.Foundation.Grid.IGridData_Extensions')
## IGridData_Extensions.CellToEdge(IGridData, int, int) Method
returns the logical edge index for a cell/face index pair  
```csharp
public static int CellToEdge(this BoSSS.Foundation.Grid.IGridData g, int jCell, int iFace);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_CellToEdge(BoSSS_Foundation_Grid_IGridData_int_int)_g'></a>
`g` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
  
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_CellToEdge(BoSSS_Foundation_Grid_IGridData_int_int)_jCell'></a>
`jCell` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
local cell index  
  
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_CellToEdge(BoSSS_Foundation_Grid_IGridData_int_int)_iFace'></a>
`iFace` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
face index (with respect tor the face numbering of the reference element [NoOfFaces](RefElement_NoOfFaces.md 'BoSSS.Foundation.Grid.RefElements.RefElement.NoOfFaces'))  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
