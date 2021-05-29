#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[SubGrid](SubGrid.md 'BoSSS.Foundation.Grid.SubGrid')
## SubGrid.ComputeLocalCellIndex2SubgridIndex() Method
Computes [LocalCellIndex2SubgridIndex](SubGrid_LocalCellIndex2SubgridIndex.md 'BoSSS.Foundation.Grid.SubGrid.LocalCellIndex2SubgridIndex'). Invokes  
[ComputeSubgridIndex2LocalCellIndex()](SubGrid_ComputeSubgridIndex2LocalCellIndex().md 'BoSSS.Foundation.Grid.SubGrid.ComputeSubgridIndex2LocalCellIndex()') which requires MPI  
communication.  
```csharp
private int[] ComputeLocalCellIndex2SubgridIndex();
```
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
