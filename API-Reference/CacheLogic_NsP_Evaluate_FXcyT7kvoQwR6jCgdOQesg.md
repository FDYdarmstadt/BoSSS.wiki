#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Caching](BoSSS_Foundation_Caching.md 'BoSSS.Foundation.Caching').[CacheLogic_NsP](CacheLogic_NsP.md 'BoSSS.Foundation.Caching.CacheLogic_NsP')
## CacheLogic_NsP.Evaluate(NodeSet, int) Method
Evaluation of Values that should subsequently be cached.  
```csharp
protected abstract ilPSP.MultidimensionalArray Evaluate(BoSSS.Foundation.NodeSet Nodes, int Degree);
```
#### Parameters
<a name='BoSSS_Foundation_Caching_CacheLogic_NsP_Evaluate(BoSSS_Foundation_NodeSet_int)_Nodes'></a>
`Nodes` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
Points/Nodes to evaluate in the reference coordinate system;  
<list type="bullet">
  <item>1st index: node index</item>
  <item>2nd index: spatial dimension; (0 for 1D; 0,1 for 2D; 0,1,2 for 3D)</item>
</list>
  
<a name='BoSSS_Foundation_Caching_CacheLogic_NsP_Evaluate(BoSSS_Foundation_NodeSet_int)_Degree'></a>
`Degree` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
polynomial degree
  
#### Returns
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
