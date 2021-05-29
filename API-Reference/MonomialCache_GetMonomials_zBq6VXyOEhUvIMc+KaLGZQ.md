#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Caching](BoSSS_Foundation_Caching.md 'BoSSS.Foundation.Caching').[MonomialCache](MonomialCache.md 'BoSSS.Foundation.Caching.MonomialCache')
## MonomialCache.GetMonomials(NodeSet, int) Method
Evaluates the monomials at [NS](MonomialCache_GetMonomials_zBq6VXyOEhUvIMc+KaLGZQ.md#BoSSS_Foundation_Caching_MonomialCache_GetMonomials(BoSSS_Foundation_NodeSet_int)_NS 'BoSSS.Foundation.Caching.MonomialCache.GetMonomials(BoSSS.Foundation.NodeSet, int).NS') up to the  
[degree](MonomialCache_GetMonomials_zBq6VXyOEhUvIMc+KaLGZQ.md#BoSSS_Foundation_Caching_MonomialCache_GetMonomials(BoSSS_Foundation_NodeSet_int)_degree 'BoSSS.Foundation.Caching.MonomialCache.GetMonomials(BoSSS.Foundation.NodeSet, int).degree') of this polynomial  
```csharp
public ilPSP.MultidimensionalArray GetMonomials(BoSSS.Foundation.NodeSet NS, int degree);
```
#### Parameters
<a name='BoSSS_Foundation_Caching_MonomialCache_GetMonomials(BoSSS_Foundation_NodeSet_int)_NS'></a>
`NS` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
Points at which the monomials should be evaluated;  
1st index: Point index;  
2nd index: Spatial coordinate index;  
  
<a name='BoSSS_Foundation_Caching_MonomialCache_GetMonomials(BoSSS_Foundation_NodeSet_int)_degree'></a>
`degree` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Required degree.  
  
#### Returns
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Evaluated monomials at [NS](MonomialCache_GetMonomials_zBq6VXyOEhUvIMc+KaLGZQ.md#BoSSS_Foundation_Caching_MonomialCache_GetMonomials(BoSSS_Foundation_NodeSet_int)_NS 'BoSSS.Foundation.Caching.MonomialCache.GetMonomials(BoSSS.Foundation.NodeSet, int).NS');  
1st index: Point index;  
2nd index: Spatial coordinate index;  
3rd index: Exponent  
If monomials are already cached for degree higher than [degree](MonomialCache_GetMonomials_zBq6VXyOEhUvIMc+KaLGZQ.md#BoSSS_Foundation_Caching_MonomialCache_GetMonomials(BoSSS_Foundation_NodeSet_int)_degree 'BoSSS.Foundation.Caching.MonomialCache.GetMonomials(BoSSS.Foundation.NodeSet, int).degree'), these are returned, so the is   
range of the third index may be higher than expected.  
