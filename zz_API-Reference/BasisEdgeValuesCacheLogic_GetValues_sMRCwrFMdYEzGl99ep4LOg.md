#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Caching](BoSSS_Foundation_Caching.md 'BoSSS.Foundation.Caching').[BasisEdgeValuesCacheLogic](BasisEdgeValuesCacheLogic.md 'BoSSS.Foundation.Caching.BasisEdgeValuesCacheLogic')
## BasisEdgeValuesCacheLogic.GetValues(NodeSet, int, int, int) Method
Evaluation of basis values for all ege-to-cell transformation within a specific range of edges  
```csharp
public ilPSP.MultidimensionalArray GetValues(BoSSS.Foundation.NodeSet NS, int e0, int Len, int Degree);
```
#### Parameters
<a name='BoSSS_Foundation_Caching_BasisEdgeValuesCacheLogic_GetValues(BoSSS_Foundation_NodeSet_int_int_int)_NS'></a>
`NS` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
Node-Set
  
<a name='BoSSS_Foundation_Caching_BasisEdgeValuesCacheLogic_GetValues(BoSSS_Foundation_NodeSet_int_int_int)_e0'></a>
`e0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
start of edge-range to consider
  
<a name='BoSSS_Foundation_Caching_BasisEdgeValuesCacheLogic_GetValues(BoSSS_Foundation_NodeSet_int_int_int)_Len'></a>
`Len` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
length of range to consider
  
<a name='BoSSS_Foundation_Caching_BasisEdgeValuesCacheLogic_GetValues(BoSSS_Foundation_NodeSet_int_int_int)_Degree'></a>
`Degree` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
- 1st index: edge-to-cell transformation index, for some specific edge obtained throug [Edge2CellTrafoIndex](IGeometricalEdgeData_Edge2CellTrafoIndex.md 'BoSSS.Foundation.Grid.IGeometricalEdgeData.Edge2CellTrafoIndex')  
- 2nd index: node index, correlates with nodes in [NS](BasisEdgeValuesCacheLogic_GetValues_sMRCwrFMdYEzGl99ep4LOg.md#BoSSS_Foundation_Caching_BasisEdgeValuesCacheLogic_GetValues(BoSSS_Foundation_NodeSet_int_int_int)_NS 'BoSSS.Foundation.Caching.BasisEdgeValuesCacheLogic.GetValues(BoSSS.Foundation.NodeSet, int, int, int).NS')  
- 3rd index: DG mode index  
- 4th index (if available): spatial direction  
