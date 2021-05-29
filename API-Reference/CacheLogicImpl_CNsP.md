#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Caching](BoSSS_Foundation_Caching.md 'BoSSS.Foundation.Caching')
## CacheLogicImpl_CNsP Class
Cache-logic for data which depends on cell, [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet') and polynomial degree  
```csharp
public class CacheLogicImpl_CNsP
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; CacheLogicImpl_CNsP  

| Constructors | |
| :--- | :--- |
| [CacheLogicImpl_CNsP(IGridData, Action&lt;NodeSet,int,int,int,MultidimensionalArray&gt;, Func&lt;int,int,int,NodeSet,MultidimensionalArray&gt;)](CacheLogicImpl_CNsP__ctor_qRYVgFIe9oYpbalV17st6g.md 'BoSSS.Foundation.Caching.CacheLogicImpl_CNsP.CacheLogicImpl_CNsP(BoSSS.Foundation.Grid.IGridData, System.Action&lt;BoSSS.Foundation.NodeSet,int,int,int,ilPSP.MultidimensionalArray&gt;, System.Func&lt;int,int,int,BoSSS.Foundation.NodeSet,ilPSP.MultidimensionalArray&gt;)') | ctor.<br/> |
| [CacheLogicImpl_CNsP(IGridData, Action&lt;NodeSet,int,int,int,MultidimensionalArray&gt;, Func&lt;int,int,int,int[]&gt;)](CacheLogicImpl_CNsP__ctor_hkWxioSu6AiR3CGIT4605Q.md 'BoSSS.Foundation.Caching.CacheLogicImpl_CNsP.CacheLogicImpl_CNsP(BoSSS.Foundation.Grid.IGridData, System.Action&lt;BoSSS.Foundation.NodeSet,int,int,int,ilPSP.MultidimensionalArray&gt;, System.Func&lt;int,int,int,int[]&gt;)') | ctor.<br/> |

| Properties | |
| :--- | :--- |
| [GridData](CacheLogicImpl_CNsP_GridData.md 'BoSSS.Foundation.Caching.CacheLogicImpl_CNsP.GridData') | Grid reference.<br/> |

| Methods | |
| :--- | :--- |
| [Clear()](CacheLogicImpl_CNsP_Clear().md 'BoSSS.Foundation.Caching.CacheLogicImpl_CNsP.Clear()') | Disposes all chached values.<br/> |
| [GetValue_Cell(NodeSet, int, int, int)](CacheLogicImpl_CNsP_GetValue_Cell_flPeN8KMwV4D_huSlz+ElQ.md 'BoSSS.Foundation.Caching.CacheLogicImpl_CNsP.GetValue_Cell(BoSSS.Foundation.NodeSet, int, int, int)') | returns the values for node set [NS](CacheLogicImpl_CNsP_GetValue_Cell_flPeN8KMwV4D_huSlz+ElQ.md#BoSSS_Foundation_Caching_CacheLogicImpl_CNsP_GetValue_Cell(BoSSS_Foundation_NodeSet_int_int_int)_NS 'BoSSS.Foundation.Caching.CacheLogicImpl_CNsP.GetValue_Cell(BoSSS.Foundation.NodeSet, int, int, int).NS'),<br/>in the cells (with local index) [j0](CacheLogicImpl_CNsP_GetValue_Cell_flPeN8KMwV4D_huSlz+ElQ.md#BoSSS_Foundation_Caching_CacheLogicImpl_CNsP_GetValue_Cell(BoSSS_Foundation_NodeSet_int_int_int)_j0 'BoSSS.Foundation.Caching.CacheLogicImpl_CNsP.GetValue_Cell(BoSSS.Foundation.NodeSet, int, int, int).j0') (including)<br/>to [j0](CacheLogicImpl_CNsP_GetValue_Cell_flPeN8KMwV4D_huSlz+ElQ.md#BoSSS_Foundation_Caching_CacheLogicImpl_CNsP_GetValue_Cell(BoSSS_Foundation_NodeSet_int_int_int)_j0 'BoSSS.Foundation.Caching.CacheLogicImpl_CNsP.GetValue_Cell(BoSSS.Foundation.NodeSet, int, int, int).j0')+[Len](CacheLogicImpl_CNsP_GetValue_Cell_flPeN8KMwV4D_huSlz+ElQ.md#BoSSS_Foundation_Caching_CacheLogicImpl_CNsP_GetValue_Cell(BoSSS_Foundation_NodeSet_int_int_int)_Len 'BoSSS.Foundation.Caching.CacheLogicImpl_CNsP.GetValue_Cell(BoSSS.Foundation.NodeSet, int, int, int).Len') (excluding).<br/> |
| [GetValue_EdgeDV(NodeSet, int, int, int)](CacheLogicImpl_CNsP_GetValue_EdgeDV_J7STWA2V5McJgJ3Yzy+RTg.md 'BoSSS.Foundation.Caching.CacheLogicImpl_CNsP.GetValue_EdgeDV(BoSSS.Foundation.NodeSet, int, int, int)') | Double-value (i.e. values for IN- and OUT-cell) evaluation at edges,<br/>used for properties which ar discontinuous at edges.<br/> |
