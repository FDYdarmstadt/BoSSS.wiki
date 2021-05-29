#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[SubGrid](SubGrid.md 'BoSSS.Foundation.Grid.SubGrid')
## SubGrid.SubgridIndex2LocalCellIndex Property
mapping from subgrid indices to local (within the current MPI  
process) cell indices;<br />  
index: a subgrid index <em>k</em>, i.e. 0 ≤ <em>k</em> <  
[LocalNoOfCells](SubGrid_LocalNoOfCells.md 'BoSSS.Foundation.Grid.SubGrid.LocalNoOfCells'), or a negative number if cell  
<em>j</em> is not contained in the subgrid;<br />  
content: a local cell index <em>j</em>, i.e. 0 ≤  
<em>j</em> < [GridData.CellData.NoOfCells](https://docs.microsoft.com/en-us/dotnet/api/GridData.CellData.NoOfCells 'GridData.CellData.NoOfCells');  
```csharp
public int[] SubgridIndex2LocalCellIndex { get; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
### Remarks
The inverse of this mapping is  
[LocalCellIndex2SubgridIndex](SubGrid_LocalCellIndex2SubgridIndex.md 'BoSSS.Foundation.Grid.SubGrid.LocalCellIndex2SubgridIndex'); The array is/should be  
sorted in ascending order;  
