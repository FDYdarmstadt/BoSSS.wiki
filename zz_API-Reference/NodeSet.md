#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## NodeSet Class
Extends the functionality of the [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')-class to support caching.  
```csharp
public class NodeSet : ilPSP.MultidimensionalArray
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray') &#129106; NodeSet  

| Constructors | |
| :--- | :--- |
| [NodeSet(RefElement, double[,])](NodeSet__ctor_x3n0QUq_y+GOjQ22usn4tQ.md 'BoSSS.Foundation.NodeSet.NodeSet(BoSSS.Foundation.Grid.RefElements.RefElement, double[,])') | Constructor: initializes this node set as a (non-shallow) clone of the array [nds](NodeSet__ctor_x3n0QUq_y+GOjQ22usn4tQ.md#BoSSS_Foundation_NodeSet_NodeSet(BoSSS_Foundation_Grid_RefElements_RefElement_double___)_nds 'BoSSS.Foundation.NodeSet.NodeSet(BoSSS.Foundation.Grid.RefElements.RefElement, double[,]).nds').<br/> |
| [NodeSet(RefElement, double[])](NodeSet__ctor_c81ozkaMlJzgqZQlCVMTNw.md 'BoSSS.Foundation.NodeSet.NodeSet(BoSSS.Foundation.Grid.RefElements.RefElement, double[])') | Constructor: initializes this node set<br/>containing only one point [point](NodeSet__ctor_c81ozkaMlJzgqZQlCVMTNw.md#BoSSS_Foundation_NodeSet_NodeSet(BoSSS_Foundation_Grid_RefElements_RefElement_double__)_point 'BoSSS.Foundation.NodeSet.NodeSet(BoSSS.Foundation.Grid.RefElements.RefElement, double[]).point').<br/> |
| [NodeSet(RefElement, MultidimensionalArray)](NodeSet__ctor_IrG0dZ01qwiKw9ixqTl8Pw.md 'BoSSS.Foundation.NodeSet.NodeSet(BoSSS.Foundation.Grid.RefElements.RefElement, ilPSP.MultidimensionalArray)') | Constructor: initializes this node set as a (non-shallow) clone of the array [nds](NodeSet__ctor_IrG0dZ01qwiKw9ixqTl8Pw.md#BoSSS_Foundation_NodeSet_NodeSet(BoSSS_Foundation_Grid_RefElements_RefElement_ilPSP_MultidimensionalArray)_nds 'BoSSS.Foundation.NodeSet.NodeSet(BoSSS.Foundation.Grid.RefElements.RefElement, ilPSP.MultidimensionalArray).nds').<br/> |
| [NodeSet(RefElement, Vector)](NodeSet__ctor_gliJ73D2PeE0LDddU83u_A.md 'BoSSS.Foundation.NodeSet.NodeSet(BoSSS.Foundation.Grid.RefElements.RefElement, ilPSP.Vector)') | Constructor: initializes this node set<br/>containing only one point [point](NodeSet__ctor_gliJ73D2PeE0LDddU83u_A.md#BoSSS_Foundation_NodeSet_NodeSet(BoSSS_Foundation_Grid_RefElements_RefElement_ilPSP_Vector)_point 'BoSSS.Foundation.NodeSet.NodeSet(BoSSS.Foundation.Grid.RefElements.RefElement, ilPSP.Vector).point').<br/> |
| [NodeSet(RefElement, int, int)](NodeSet__ctor_wplBMo1Nup+cafwWiCI3sg.md 'BoSSS.Foundation.NodeSet.NodeSet(BoSSS.Foundation.Grid.RefElements.RefElement, int, int)') | Creates a node set with all nodes set to 0 -- these values can still be changed.<br/>Use this constructor with care!<br/>Note that this node set is in an invalid state until [ilPSP.MultidimensionalArray.LockForever](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray.LockForever 'ilPSP.MultidimensionalArray.LockForever') is called.<br/> |

| Properties | |
| :--- | :--- |
| [NoOfNodes](NodeSet_NoOfNodes.md 'BoSSS.Foundation.NodeSet.NoOfNodes') | Number of nodes; equal to the 0-th dimension of this array.<br/> |
| [RefElement](NodeSet_RefElement.md 'BoSSS.Foundation.NodeSet.RefElement') | The reference element for which this node set is valid; since cached values,<br/>like basis polynomials at nodes depend on the reference element,<br/>the node set needs to be associated with the reference element.<br/> |
| [Reference](NodeSet_Reference.md 'BoSSS.Foundation.NodeSet.Reference') | unique refenence number for the node set.<br/> |
| [SpatialDimension](NodeSet_SpatialDimension.md 'BoSSS.Foundation.NodeSet.SpatialDimension') | Vector length of the nodes in this node set; equal to the 1-st dimension of this array.<br/> |

| Methods | |
| :--- | :--- |
| [CloneAs()](NodeSet_CloneAs().md 'BoSSS.Foundation.NodeSet.CloneAs()') | Clones this node set.<br/> |
| [GetEdgeRefElementIndex(IGridData)](NodeSet_GetEdgeRefElementIndex_MUMw3knWYeOI3BBsEKj_Kg.md 'BoSSS.Foundation.NodeSet.GetEdgeRefElementIndex(BoSSS.Foundation.Grid.IGridData)') | The index of [RefElement](NodeSet_RefElement.md 'BoSSS.Foundation.NodeSet.RefElement') within the <br/>reference elements for edges in grid [gridData](NodeSet_GetEdgeRefElementIndex_MUMw3knWYeOI3BBsEKj_Kg.md#BoSSS_Foundation_NodeSet_GetEdgeRefElementIndex(BoSSS_Foundation_Grid_IGridData)_gridData 'BoSSS.Foundation.NodeSet.GetEdgeRefElementIndex(BoSSS.Foundation.Grid.IGridData).gridData') |
| [GetNodeCoordinateSystem(IGridData)](NodeSet_GetNodeCoordinateSystem_VfDiBuvPTyoN6bvHWbN2Iw.md 'BoSSS.Foundation.NodeSet.GetNodeCoordinateSystem(BoSSS.Foundation.Grid.IGridData)') | Determines, for a given grid [g](NodeSet_GetNodeCoordinateSystem_VfDiBuvPTyoN6bvHWbN2Iw.md#BoSSS_Foundation_NodeSet_GetNodeCoordinateSystem(BoSSS_Foundation_Grid_IGridData)_g 'BoSSS.Foundation.NodeSet.GetNodeCoordinateSystem(BoSSS.Foundation.Grid.IGridData).g'), whether <br/>this node set describes local cell-coordinates or edge-coordinates.<br/> |
| [GetVolumeNodeSet(IGridData, int)](NodeSet_GetVolumeNodeSet_sz0F8k+r7j9Avj94Z4aajA.md 'BoSSS.Foundation.NodeSet.GetVolumeNodeSet(BoSSS.Foundation.Grid.IGridData, int)') | If this is a node set defined in the edge coordinate system, this method provides <br/>the nodes transformed to the cell coordinate system.<br/> |
| [GetVolumeRefElementIndex(IGridData)](NodeSet_GetVolumeRefElementIndex_ZMD2U9P8h12KP5awOut9rA.md 'BoSSS.Foundation.NodeSet.GetVolumeRefElementIndex(BoSSS.Foundation.Grid.IGridData)') | The index of [RefElement](NodeSet_RefElement.md 'BoSSS.Foundation.NodeSet.RefElement') within the <br/>reference elements for cells in grid [gridData](NodeSet_GetVolumeRefElementIndex_ZMD2U9P8h12KP5awOut9rA.md#BoSSS_Foundation_NodeSet_GetVolumeRefElementIndex(BoSSS_Foundation_Grid_IGridData)_gridData 'BoSSS.Foundation.NodeSet.GetVolumeRefElementIndex(BoSSS.Foundation.Grid.IGridData).gridData') |
