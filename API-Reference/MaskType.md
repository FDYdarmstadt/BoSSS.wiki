#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid')
## MaskType Enum
For an execution mask ([ExecutionMask](ExecutionMask.md 'BoSSS.Foundation.Grid.ExecutionMask'), [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask'), [EdgeMask](EdgeMask.md 'BoSSS.Foundation.Grid.EdgeMask')),  
whether it refers to logical entities (e.g. aggregation cells) or   
geometrical entities (i.e. the parts of an aggregate cell).  
```csharp
public enum MaskType

```
#### Fields
<a name='BoSSS_Foundation_Grid_MaskType_Geometrical'></a>
`Geometrical` -1  
Execution mask is defined on geometrical cells resp. edges  
([iGeomCells](IGridData_iGeomCells.md 'BoSSS.Foundation.Grid.IGridData.iGeomCells') resp. [iGeomEdges](IGridData_iGeomEdges.md 'BoSSS.Foundation.Grid.IGridData.iGeomEdges')).  
  
<a name='BoSSS_Foundation_Grid_MaskType_Logical'></a>
`Logical` 0  
Execution mask is defined on logical cells resp. edges  
([iLogicalCells](IGridData_iLogicalCells.md 'BoSSS.Foundation.Grid.IGridData.iLogicalCells') resp. [iLogicalEdges](IGridData_iLogicalEdges.md 'BoSSS.Foundation.Grid.IGridData.iLogicalEdges')).  
  
