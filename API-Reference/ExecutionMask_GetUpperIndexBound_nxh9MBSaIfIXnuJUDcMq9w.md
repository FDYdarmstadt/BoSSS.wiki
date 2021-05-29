#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[ExecutionMask](ExecutionMask.md 'BoSSS.Foundation.Grid.ExecutionMask')
## ExecutionMask.GetUpperIndexBound(IGridData) Method
Retrieves the upper limit of the index range, depending on the type of mask:  
- [NoOfLocalUpdatedCells](ILogicalCellData_NoOfLocalUpdatedCells.md 'BoSSS.Foundation.Grid.ILogicalCellData.NoOfLocalUpdatedCells'), for logical cell mask ([CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask'), [Logical](MaskType.md#BoSSS_Foundation_Grid_MaskType_Logical 'BoSSS.Foundation.Grid.MaskType.Logical'))  
- [Count](IGeometricalCellsData_Count.md 'BoSSS.Foundation.Grid.IGeometricalCellsData.Count'), for geometrical cell mask ([CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask'), [Geometrical](MaskType.md#BoSSS_Foundation_Grid_MaskType_Geometrical 'BoSSS.Foundation.Grid.MaskType.Geometrical'))  
- [Count](ILogicalEdgeData_Count.md 'BoSSS.Foundation.Grid.ILogicalEdgeData.Count'), for logical edge mask ([EdgeMask](EdgeMask.md 'BoSSS.Foundation.Grid.EdgeMask'), [Logical](MaskType.md#BoSSS_Foundation_Grid_MaskType_Logical 'BoSSS.Foundation.Grid.MaskType.Logical'))  
- [Count](IGeometricalEdgeData_Count.md 'BoSSS.Foundation.Grid.IGeometricalEdgeData.Count'), for geometrical edge mask ([EdgeMask](EdgeMask.md 'BoSSS.Foundation.Grid.EdgeMask'), [Geometrical](MaskType.md#BoSSS_Foundation_Grid_MaskType_Geometrical 'BoSSS.Foundation.Grid.MaskType.Geometrical'))  
```csharp
protected abstract int GetUpperIndexBound(BoSSS.Foundation.Grid.IGridData gridData);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_ExecutionMask_GetUpperIndexBound(BoSSS_Foundation_Grid_IGridData)_gridData'></a>
`gridData` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
The grid data object referring to the grid elements that should be  
masked by an execution mask  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
