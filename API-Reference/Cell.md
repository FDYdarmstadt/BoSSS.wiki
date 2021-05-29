#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic')
## Cell Class
Represents one cell in physical domain  
```csharp
public class Cell : BoSSS.Foundation.Grid.Classic.Element,
System.ICloneable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Element](Element.md 'BoSSS.Foundation.Grid.Classic.Element') &#129106; Cell  

Implements [System.ICloneable](https://docs.microsoft.com/en-us/dotnet/api/System.ICloneable 'System.ICloneable')  

| Fields | |
| :--- | :--- |
| [CellFaceTags](Cell_CellFaceTags.md 'BoSSS.Foundation.Grid.Classic.Cell.CellFaceTags') | Alternative method to describe cell neighborship, can be used<br/>instead of [NodeIndices](Element_NodeIndices.md 'BoSSS.Foundation.Grid.Classic.Element.NodeIndices').<br/>Mandatory<br/>to specify periodic boundary conditions and connection between<br/>cells with hanging nodes. Should be null, or of length 0 if not<br/>used.<br/> |
| [CoarseningClusterID](Cell_CoarseningClusterID.md 'BoSSS.Foundation.Grid.Classic.Cell.CoarseningClusterID') | If this cell was created by adaptive mesh refinement, <br/>the siblings in the coarsening cluster can be identified by this ID/Token.<br/> |
| [CoarseningClusterSize](Cell_CoarseningClusterSize.md 'BoSSS.Foundation.Grid.Classic.Cell.CoarseningClusterSize') | If this cell was created by adaptive mesh refinement, <br/>the number of siblings in the coarsening cluster.<br/> |
| [CoarseningLeafIndex](Cell_CoarseningLeafIndex.md 'BoSSS.Foundation.Grid.Classic.Cell.CoarseningLeafIndex') | If this cell was created by adaptive mesh refinement, <br/>the index within the coarsening cluster.<br/> |
| [ParentCell](Cell_ParentCell.md 'BoSSS.Foundation.Grid.Classic.Cell.ParentCell') | If this cell was created by adaptive mesh refinement, <br/>the parent cell from which this cell was created from. This member is required to be able to coarsen the mesh again.<br/> |
| [RefinementLevel](Cell_RefinementLevel.md 'BoSSS.Foundation.Grid.Classic.Cell.RefinementLevel') | How often the cell was refined.<br/> |

| Methods | |
| :--- | :--- |
| [Clone()](Cell_Clone().md 'BoSSS.Foundation.Grid.Classic.Cell.Clone()') | clone<br/> |
