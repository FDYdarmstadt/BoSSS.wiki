#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IGeometricalCellsData](IGeometricalCellsData.md 'BoSSS.Foundation.Grid.IGeometricalCellsData')
## IGeometricalCellsData.GetNoOfSimilarConsecutiveCells(CellInfo, int, int) Method
Aids the vectorization of various code parts.  
```csharp
int GetNoOfSimilarConsecutiveCells(BoSSS.Foundation.Grid.CellInfo mask, int j0, int Lmax);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_IGeometricalCellsData_GetNoOfSimilarConsecutiveCells(BoSSS_Foundation_Grid_CellInfo_int_int)_mask'></a>
`mask` [CellInfo](CellInfo.md 'BoSSS.Foundation.Grid.CellInfo')  
masks which properties of the cell information (see  
[InfoFlags](IGeometricalCellsData_InfoFlags.md 'BoSSS.Foundation.Grid.IGeometricalCellsData.InfoFlags')) should be considered.  
  
<a name='BoSSS_Foundation_Grid_IGeometricalCellsData_GetNoOfSimilarConsecutiveCells(BoSSS_Foundation_Grid_CellInfo_int_int)_j0'></a>
`j0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
start index.
  
<a name='BoSSS_Foundation_Grid_IGeometricalCellsData_GetNoOfSimilarConsecutiveCells(BoSSS_Foundation_Grid_CellInfo_int_int)_Lmax'></a>
`Lmax` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
upper limit for the return value of this function  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
the number of consecutive cells after cell  
[j0](IGeometricalCellsData_GetNoOfSimilarConsecutiveCells_iy9lEqRhZtKLPnSaL_6l0Q.md#BoSSS_Foundation_Grid_IGeometricalCellsData_GetNoOfSimilarConsecutiveCells(BoSSS_Foundation_Grid_CellInfo_int_int)_j0 'BoSSS.Foundation.Grid.IGeometricalCellsData.GetNoOfSimilarConsecutiveCells(BoSSS.Foundation.Grid.CellInfo, int, int).j0'), which share the same information flags,  
or [Lmax](IGeometricalCellsData_GetNoOfSimilarConsecutiveCells_iy9lEqRhZtKLPnSaL_6l0Q.md#BoSSS_Foundation_Grid_IGeometricalCellsData_GetNoOfSimilarConsecutiveCells(BoSSS_Foundation_Grid_CellInfo_int_int)_Lmax 'BoSSS.Foundation.Grid.IGeometricalCellsData.GetNoOfSimilarConsecutiveCells(BoSSS.Foundation.Grid.CellInfo, int, int).Lmax'), whichever is lower.  
