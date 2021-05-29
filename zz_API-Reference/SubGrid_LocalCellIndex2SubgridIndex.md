#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[SubGrid](SubGrid.md 'BoSSS.Foundation.Grid.SubGrid')
## SubGrid.LocalCellIndex2SubgridIndex Property
mapping from local (within the current MPI process) cell indices to  
the subgrid;<br />  
index: a local cell index <em>j</em>, i.e. 0 ≤ <em>j</em> <  
[GridData.CellData.NoOfCells](https://docs.microsoft.com/en-us/dotnet/api/GridData.CellData.NoOfCells 'GridData.CellData.NoOfCells');<br />  
content: a subgrid index <em>k</em>, i.e. 0 ≤ <em>k</em> <  
[LocalNoOfCells](SubGrid_LocalNoOfCells.md 'BoSSS.Foundation.Grid.SubGrid.LocalNoOfCells'), or a negative number if cell  
<em>j</em> is not contained in the subgrid.;  
```csharp
public int[] LocalCellIndex2SubgridIndex { get; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
### Remarks
The inverse of this mapping is  
[SubgridIndex2LocalCellIndex](SubGrid_SubgridIndex2LocalCellIndex.md 'BoSSS.Foundation.Grid.SubGrid.SubgridIndex2LocalCellIndex');<br />  
For performance reasons, this array is only computed once, and  
never cloned;  
