#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IGridData_Extensions](IGridData_Extensions.md 'BoSSS.Foundation.Grid.IGridData_Extensions')
## IGridData_Extensions.GetGeometricCellChunks(CellMask, int, CellInfo) Method
Returns an enumeration of geometrical cell chunks (first index an length) for a given cell mask.  
```csharp
public static System.Collections.Generic.IEnumerable<System.Tuple<int,int>> GetGeometricCellChunks(this BoSSS.Foundation.Grid.CellMask CM, int MaxVecLen, BoSSS.Foundation.Grid.CellInfo ConsecutiveMask=BoSSS.Foundation.Grid.CellInfo.Undefined);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_GetGeometricCellChunks(BoSSS_Foundation_Grid_CellMask_int_BoSSS_Foundation_Grid_CellInfo)_CM'></a>
`CM` [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
  
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_GetGeometricCellChunks(BoSSS_Foundation_Grid_CellMask_int_BoSSS_Foundation_Grid_CellInfo)_MaxVecLen'></a>
`MaxVecLen` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_GetGeometricCellChunks(BoSSS_Foundation_Grid_CellMask_int_BoSSS_Foundation_Grid_CellInfo)_ConsecutiveMask'></a>
`ConsecutiveMask` [CellInfo](CellInfo.md 'BoSSS.Foundation.Grid.CellInfo')  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.Tuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
