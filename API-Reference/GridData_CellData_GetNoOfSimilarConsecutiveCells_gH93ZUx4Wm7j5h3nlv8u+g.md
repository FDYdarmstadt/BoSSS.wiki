#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData').[CellData](GridData_CellData.md 'BoSSS.Foundation.Grid.Classic.GridData.CellData')
## GridData.CellData.GetNoOfSimilarConsecutiveCells(CellInfo, int, int) Method
Aids the vectorization of various code parts.  
```csharp
public int GetNoOfSimilarConsecutiveCells(BoSSS.Foundation.Grid.CellInfo mask, int j0, int Lmax);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridData_CellData_GetNoOfSimilarConsecutiveCells(BoSSS_Foundation_Grid_CellInfo_int_int)_mask'></a>
`mask` [CellInfo](CellInfo.md 'BoSSS.Foundation.Grid.CellInfo')  
masks which properties of the cell information (see  
[InfoFlags](GridData_CellData_InfoFlags.md 'BoSSS.Foundation.Grid.Classic.GridData.CellData.InfoFlags')) should be considered.  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_CellData_GetNoOfSimilarConsecutiveCells(BoSSS_Foundation_Grid_CellInfo_int_int)_j0'></a>
`j0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
start index.
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_CellData_GetNoOfSimilarConsecutiveCells(BoSSS_Foundation_Grid_CellInfo_int_int)_Lmax'></a>
`Lmax` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
upper limit for the return value of this function  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
the number of consecutive cells after cell  
[j0](GridData_CellData_GetNoOfSimilarConsecutiveCells_gH93ZUx4Wm7j5h3nlv8u+g.md#BoSSS_Foundation_Grid_Classic_GridData_CellData_GetNoOfSimilarConsecutiveCells(BoSSS_Foundation_Grid_CellInfo_int_int)_j0 'BoSSS.Foundation.Grid.Classic.GridData.CellData.GetNoOfSimilarConsecutiveCells(BoSSS.Foundation.Grid.CellInfo, int, int).j0'), which share the same information flags,  
or [Lmax](GridData_CellData_GetNoOfSimilarConsecutiveCells_gH93ZUx4Wm7j5h3nlv8u+g.md#BoSSS_Foundation_Grid_Classic_GridData_CellData_GetNoOfSimilarConsecutiveCells(BoSSS_Foundation_Grid_CellInfo_int_int)_Lmax 'BoSSS.Foundation.Grid.Classic.GridData.CellData.GetNoOfSimilarConsecutiveCells(BoSSS.Foundation.Grid.CellInfo, int, int).Lmax'), whichever is lower.  

Implements [GetNoOfSimilarConsecutiveCells(CellInfo, int, int)](IGeometricalCellsData_GetNoOfSimilarConsecutiveCells_iy9lEqRhZtKLPnSaL_6l0Q.md 'BoSSS.Foundation.Grid.IGeometricalCellsData.GetNoOfSimilarConsecutiveCells(BoSSS.Foundation.Grid.CellInfo, int, int)')  
