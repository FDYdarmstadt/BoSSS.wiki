#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')
## NodeSet.GetVolumeNodeSet(IGridData, int) Method
If this is a node set defined in the edge coordinate system, this method provides   
the nodes transformed to the cell coordinate system.  
```csharp
public BoSSS.Foundation.NodeSet GetVolumeNodeSet(BoSSS.Foundation.Grid.IGridData g, int Edge2CellTrafoIndex);
```
#### Parameters
<a name='BoSSS_Foundation_NodeSet_GetVolumeNodeSet(BoSSS_Foundation_Grid_IGridData_int)_g'></a>
`g` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
  
<a name='BoSSS_Foundation_NodeSet_GetVolumeNodeSet(BoSSS_Foundation_Grid_IGridData_int)_Edge2CellTrafoIndex'></a>
`Edge2CellTrafoIndex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The transformation index (from edge to cell coordinate system), i.e. an index into [Edge2CellTrafos](GridData_EdgeData_Edge2CellTrafos.md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData.Edge2CellTrafos'),  
see also [Edge2CellTrafoIndex](GridData_EdgeData_Edge2CellTrafoIndex.md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData.Edge2CellTrafoIndex').  
  
#### Returns
[NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
