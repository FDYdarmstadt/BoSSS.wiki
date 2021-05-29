#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Caching](BoSSS_Foundation_Caching.md 'BoSSS.Foundation.Caching')
## MonomialCache Class
Caches monomials ( e.g. \f$ x \f$, \f$ x y \f$, \f$ x y^2 \f$) for node sets.   
A global singleton, see [Instance](MonomialCache_Instance.md 'BoSSS.Foundation.Caching.MonomialCache.Instance').  
```csharp
public class MonomialCache : BoSSS.Foundation.Caching.CacheLogic_NsP
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [CacheLogic_NsP](CacheLogic_NsP.md 'BoSSS.Foundation.Caching.CacheLogic_NsP') &#129106; MonomialCache  

| Properties | |
| :--- | :--- |
| [Instance](MonomialCache_Instance.md 'BoSSS.Foundation.Caching.MonomialCache.Instance') | Access to the single, global instance.<br/> |

| Methods | |
| :--- | :--- |
| [Evaluate(NodeSet, int)](MonomialCache_Evaluate_NVzwGi1pSBW2NaiMKackZg.md 'BoSSS.Foundation.Caching.MonomialCache.Evaluate(BoSSS.Foundation.NodeSet, int)') | Un-cached evaluation of monomials at nodes [Nodes](MonomialCache_Evaluate_NVzwGi1pSBW2NaiMKackZg.md#BoSSS_Foundation_Caching_MonomialCache_Evaluate(BoSSS_Foundation_NodeSet_int)_Nodes 'BoSSS.Foundation.Caching.MonomialCache.Evaluate(BoSSS.Foundation.NodeSet, int).Nodes')<br/>up to degree [Degree](MonomialCache_Evaluate_NVzwGi1pSBW2NaiMKackZg.md#BoSSS_Foundation_Caching_MonomialCache_Evaluate(BoSSS_Foundation_NodeSet_int)_Degree 'BoSSS.Foundation.Caching.MonomialCache.Evaluate(BoSSS.Foundation.NodeSet, int).Degree').<br/> |
| [GetMonomials(NodeSet, int)](MonomialCache_GetMonomials_zBq6VXyOEhUvIMc+KaLGZQ.md 'BoSSS.Foundation.Caching.MonomialCache.GetMonomials(BoSSS.Foundation.NodeSet, int)') | Evaluates the monomials at [NS](MonomialCache_GetMonomials_zBq6VXyOEhUvIMc+KaLGZQ.md#BoSSS_Foundation_Caching_MonomialCache_GetMonomials(BoSSS_Foundation_NodeSet_int)_NS 'BoSSS.Foundation.Caching.MonomialCache.GetMonomials(BoSSS.Foundation.NodeSet, int).NS') up to the<br/>[degree](MonomialCache_GetMonomials_zBq6VXyOEhUvIMc+KaLGZQ.md#BoSSS_Foundation_Caching_MonomialCache_GetMonomials(BoSSS_Foundation_NodeSet_int)_degree 'BoSSS.Foundation.Caching.MonomialCache.GetMonomials(BoSSS.Foundation.NodeSet, int).degree') of this polynomial<br/> |
