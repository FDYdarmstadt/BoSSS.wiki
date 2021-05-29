#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Caching](BoSSS_Foundation_Caching.md 'BoSSS.Foundation.Caching')
## CacheLogic_CNs Class
Cache-logic for data which depends on cell and [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet').  
```csharp
public abstract class CacheLogic_CNs
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; CacheLogic_CNs  

Derived  
&#8627; [CacheLogicImplBy_CNs](CacheLogicImplBy_CNs.md 'BoSSS.Foundation.Caching.CacheLogicImplBy_CNs')  

| Constructors | |
| :--- | :--- |
| [CacheLogic_CNs(IGridData)](CacheLogic_CNs__ctor_Eie7LK7i4nV1SmJ76PBCCg.md 'BoSSS.Foundation.Caching.CacheLogic_CNs.CacheLogic_CNs(BoSSS.Foundation.Grid.IGridData)') | constructor<br/> |

| Properties | |
| :--- | :--- |
| [GridData](CacheLogic_CNs_GridData.md 'BoSSS.Foundation.Caching.CacheLogic_CNs.GridData') | The grid; required since one key into the cache logic is the cell index.<br/> |

| Methods | |
| :--- | :--- |
| [Allocate(int, int, NodeSet)](CacheLogic_CNs_Allocate_Jn4CGhQ7219mP5dxWqfPvw.md 'BoSSS.Foundation.Caching.CacheLogic_CNs.Allocate(int, int, BoSSS.Foundation.NodeSet)') | Allocates memory to store results from [ComputeValues(NodeSet, int, int, MultidimensionalArray)](CacheLogic_CNs_ComputeValues_NhU1MhhdijZ17x+Tc4xnEw.md 'BoSSS.Foundation.Caching.CacheLogic_CNs.ComputeValues(BoSSS.Foundation.NodeSet, int, int, ilPSP.MultidimensionalArray)').<br/> |
| [Clear()](CacheLogic_CNs_Clear().md 'BoSSS.Foundation.Caching.CacheLogic_CNs.Clear()') | Disposes all chached values.<br/> |
| [ComputeValues(NodeSet, int, int, MultidimensionalArray)](CacheLogic_CNs_ComputeValues_NhU1MhhdijZ17x+Tc4xnEw.md 'BoSSS.Foundation.Caching.CacheLogic_CNs.ComputeValues(BoSSS.Foundation.NodeSet, int, int, ilPSP.MultidimensionalArray)') | Implementers should override this method for the computation of values which are not in the cache.<br/> |
| [GetValue_Cell(NodeSet, int, int)](CacheLogic_CNs_GetValue_Cell_QV0A0GH3RspUqjfSivRz8Q.md 'BoSSS.Foundation.Caching.CacheLogic_CNs.GetValue_Cell(BoSSS.Foundation.NodeSet, int, int)') | returns the values for nodeset [NS](CacheLogic_CNs_GetValue_Cell_QV0A0GH3RspUqjfSivRz8Q.md#BoSSS_Foundation_Caching_CacheLogic_CNs_GetValue_Cell(BoSSS_Foundation_NodeSet_int_int)_NS 'BoSSS.Foundation.Caching.CacheLogic_CNs.GetValue_Cell(BoSSS.Foundation.NodeSet, int, int).NS'),<br/>in the cells (with local index) [j0](CacheLogic_CNs_GetValue_Cell_QV0A0GH3RspUqjfSivRz8Q.md#BoSSS_Foundation_Caching_CacheLogic_CNs_GetValue_Cell(BoSSS_Foundation_NodeSet_int_int)_j0 'BoSSS.Foundation.Caching.CacheLogic_CNs.GetValue_Cell(BoSSS.Foundation.NodeSet, int, int).j0') (including)<br/>to [j0](CacheLogic_CNs_GetValue_Cell_QV0A0GH3RspUqjfSivRz8Q.md#BoSSS_Foundation_Caching_CacheLogic_CNs_GetValue_Cell(BoSSS_Foundation_NodeSet_int_int)_j0 'BoSSS.Foundation.Caching.CacheLogic_CNs.GetValue_Cell(BoSSS.Foundation.NodeSet, int, int).j0')+[Len](CacheLogic_CNs_GetValue_Cell_QV0A0GH3RspUqjfSivRz8Q.md#BoSSS_Foundation_Caching_CacheLogic_CNs_GetValue_Cell(BoSSS_Foundation_NodeSet_int_int)_Len 'BoSSS.Foundation.Caching.CacheLogic_CNs.GetValue_Cell(BoSSS.Foundation.NodeSet, int, int).Len') (excluding).<br/> |
| [GetValue_EdgeDV(NodeSet, int, int)](CacheLogic_CNs_GetValue_EdgeDV_2ARlXKa9PxFxXmy6caOEhw.md 'BoSSS.Foundation.Caching.CacheLogic_CNs.GetValue_EdgeDV(BoSSS.Foundation.NodeSet, int, int)') | Double-value (i.e. values for IN- and OUT-cell) evaluation at edges,<br/>used for properties which are discontinuous at edges (e.g. DG-fields).<br/> |
| [GetValue_EdgeSV(NodeSet, int, int)](CacheLogic_CNs_GetValue_EdgeSV_hSOw1MelOIpv4OwzzF3tug.md 'BoSSS.Foundation.Caching.CacheLogic_CNs.GetValue_EdgeSV(BoSSS.Foundation.NodeSet, int, int)') | Single-value evaluation at edges,<br/>used for properties which are unique at edges (e.g. edge normals or global coordinates).<br/> |
