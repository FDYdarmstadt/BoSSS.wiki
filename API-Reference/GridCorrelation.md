#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic')
## GridCorrelation Class
Mapping of an old to a new grid under adaptive mesh refinement (see [GridData.Adapt(IEnumerable<int>, IEnumerable<int[]>)](https://docs.microsoft.com/en-us/dotnet/api/GridData.Adapt#GridData_Adapt_IEnumerable<int>, IEnumerable<int[]>_ 'GridData.Adapt(IEnumerable<int>, IEnumerable<int[]>)').  
```csharp
public class GridCorrelation
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GridCorrelation  

| Fields | |
| :--- | :--- |
| [DestGlobalId](GridCorrelation_DestGlobalId.md 'BoSSS.Foundation.Grid.Classic.GridCorrelation.DestGlobalId') | Mapping form old cell index to GlobalId of new cells.<br/>- 1st index: local cell index into old grid<br/>- 2nd index: enumeration; for cells which are refined, this maps to the subdivisions; for coarsened cells, or cells which are not changed, the enumeration contains only one element.<br/>- content: GlobalId of destination cell<br/> |
| [GeometricMapping](GridCorrelation_GeometricMapping.md 'BoSSS.Foundation.Grid.Classic.GridCorrelation.GeometricMapping') | Affine transformation from cell-local coordinate system to cell-local coordinate system.<br/>- 1st index: cell reference element, correlates with [RefElements](GridCommons_RefElements.md 'BoSSS.Foundation.Grid.Classic.GridCommons.RefElements')<br/>- 2nd index: refinement leaf index<br/> |
| [KrefS_SubdivLeaves](GridCorrelation_KrefS_SubdivLeaves.md 'BoSSS.Foundation.Grid.Classic.GridCorrelation.KrefS_SubdivLeaves') | Subdivision nodes used for refinement.<br/>- 1st index: cell reference element, correlates with [RefElements](GridCommons_RefElements.md 'BoSSS.Foundation.Grid.Classic.GridCommons.RefElements')<br/>- 2nd index: refinement leaf index<br/> |
| [MappingIndex](GridCorrelation_MappingIndex.md 'BoSSS.Foundation.Grid.Classic.GridCorrelation.MappingIndex') | Affine transformation between old and new cells.<br/>- indexing: correlates with [DestGlobalId](GridCorrelation_DestGlobalId.md 'BoSSS.Foundation.Grid.Classic.GridCorrelation.DestGlobalId')<br/>- content: index into [GeometricMapping](GridCorrelation_GeometricMapping.md 'BoSSS.Foundation.Grid.Classic.GridCorrelation.GeometricMapping'); if negative, the mapping is the identity.<br/> |
| [OldGlobalId](GridCorrelation_OldGlobalId.md 'BoSSS.Foundation.Grid.Classic.GridCorrelation.OldGlobalId') | Mapping from old cell index to old GlobalId.<br/>- index: local cell index into old grid<br/>- content: GlobalId of respective cell<br/> |
| [Subdiv_BasisTransform](GridCorrelation_Subdiv_BasisTransform.md 'BoSSS.Foundation.Grid.Classic.GridCorrelation.Subdiv_BasisTransform') | Cache for [GetSubdivBasisTransform(int, int, int)](GridCorrelation_GetSubdivBasisTransform_NsEPgMwfADp_kJGH7XdJYg.md 'BoSSS.Foundation.Grid.Classic.GridCorrelation.GetSubdivBasisTransform(int, int, int)').<br/>- 1st index: reference element<br/>- 2nd index: subdivision node<br/>- Item 1: basis transformation matrix, [GetBasisTrafo(int)](RefElement_SubdivisionTreeNode_GetBasisTrafo_MvqwADQUPZZg6iLlBne26g.md 'BoSSS.Foundation.Grid.RefElements.RefElement.SubdivisionTreeNode.GetBasisTrafo(int)')<br/>- Item 2: Jacobian determinate, [Trafo2Root](RefElement_SubdivisionTreeNode_Trafo2Root.md 'BoSSS.Foundation.Grid.RefElements.RefElement.SubdivisionTreeNode.Trafo2Root') |
| [TargetIdx](GridCorrelation_TargetIdx.md 'BoSSS.Foundation.Grid.Classic.GridCorrelation.TargetIdx') | Mapping from local cell indices of the old grid to global cell indices of the new grid.<br/>- 1st index: local cell index into old grid<br/>- 2nd index: enumeration; for cells which are refined, this maps to the subdivisions; for coarsened cells, or cells which are not changed, the enumeration contains only one element.<br/>- content: global target index (index into new grid) of respective cell.<br/> |

| Methods | |
| :--- | :--- |
| [GetSubdivBasisTransform(int, int, int)](GridCorrelation_GetSubdivBasisTransform_NsEPgMwfADp_kJGH7XdJYg.md 'BoSSS.Foundation.Grid.Classic.GridCorrelation.GetSubdivBasisTransform(int, int, int)') | Transformation matrices, for cell subdivision, as computed by [GetBasisTrafo(int)](RefElement_SubdivisionTreeNode_GetBasisTrafo_MvqwADQUPZZg6iLlBne26g.md 'BoSSS.Foundation.Grid.RefElements.RefElement.SubdivisionTreeNode.GetBasisTrafo(int)'),<br/>are cached by this method.<br/> |
| [GetTargetMappingIndex(IPartitioning)](GridCorrelation_GetTargetMappingIndex_dhb+DuJ+b3e+y9v9b07f0w.md 'BoSSS.Foundation.Grid.Classic.GridCorrelation.GetTargetMappingIndex(ilPSP.IPartitioning)') |  |
