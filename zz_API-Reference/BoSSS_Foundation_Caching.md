#### [BoSSS.Foundation](index.md 'index')
## BoSSS.Foundation.Caching Namespace

| Classes | |
| :--- | :--- |
| [BasisEdgeValuesCacheLogic](BasisEdgeValuesCacheLogic.md 'BoSSS.Foundation.Caching.BasisEdgeValuesCacheLogic') |  |
| [Cache](Cache.md 'BoSSS.Foundation.Caching.Cache') | Cache for almost everything. All kinds of cache-logic objects<br/>may place their numerical results here and can have temy back, if they are not thrown away.<br/> |
| [CacheLogic_CNs](CacheLogic_CNs.md 'BoSSS.Foundation.Caching.CacheLogic_CNs') | Cache-logic for data which depends on cell and [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet').<br/> |
| [CacheLogic_Ns](CacheLogic_Ns.md 'BoSSS.Foundation.Caching.CacheLogic_Ns') | Cache-Logic for values which depend on [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet').<br/> |
| [CacheLogic_NsP](CacheLogic_NsP.md 'BoSSS.Foundation.Caching.CacheLogic_NsP') | Cache-Logic for values which depend on [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet') and polynomial degree.<br/> |
| [CacheLogicImpl_C](CacheLogicImpl_C.md 'BoSSS.Foundation.Caching.CacheLogicImpl_C') | Cache logic for values which depend on cell.<br/> |
| [CacheLogicImpl_CNsP](CacheLogicImpl_CNsP.md 'BoSSS.Foundation.Caching.CacheLogicImpl_CNsP') | Cache-logic for data which depends on cell, [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet') and polynomial degree<br/> |
| [CacheLogicImpl_CP](CacheLogicImpl_CP.md 'BoSSS.Foundation.Caching.CacheLogicImpl_CP') | Cache logic for values which depend on cell and polynomial degree.<br/> |
| [CacheLogicImpl_Ns](CacheLogicImpl_Ns.md 'BoSSS.Foundation.Caching.CacheLogicImpl_Ns') | Delegate-supporting version of [CacheLogic_Ns](CacheLogic_Ns.md 'BoSSS.Foundation.Caching.CacheLogic_Ns').<br/> |
| [CacheLogicImpl_NsP](CacheLogicImpl_NsP.md 'BoSSS.Foundation.Caching.CacheLogicImpl_NsP') | Delegate-supporting version of [CacheLogicImpl_NsP](CacheLogicImpl_NsP.md 'BoSSS.Foundation.Caching.CacheLogicImpl_NsP').<br/> |
| [CacheLogicImplBy_CNs](CacheLogicImplBy_CNs.md 'BoSSS.Foundation.Caching.CacheLogicImplBy_CNs') | Delegate-supporting version of [CacheLogic_CNs](CacheLogic_CNs.md 'BoSSS.Foundation.Caching.CacheLogic_CNs').<br/> |
| [CorEP_logic](CorEP_logic.md 'BoSSS.Foundation.Caching.CorEP_logic') |  |
| [EdgeNormalsCacheLogic_CNsFace](EdgeNormalsCacheLogic_CNsFace.md 'BoSSS.Foundation.Caching.EdgeNormalsCacheLogic_CNsFace') | Cache-logic for data which depends on cell, [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet') and cell-face.<br/>This one is only used for edge normals and edge integration metrics.<br/> |
| [MonomialCache](MonomialCache.md 'BoSSS.Foundation.Caching.MonomialCache') | Caches monomials ( e.g. \f$ x \f$, \f$ x y \f$, \f$ x y^2 \f$) for node sets. <br/>A global singleton, see [Instance](MonomialCache_Instance.md 'BoSSS.Foundation.Caching.MonomialCache.Instance').<br/> |

| Enums | |
| :--- | :--- |
| [CacheStrategy](CacheStrategy.md 'BoSSS.Foundation.Caching.CacheStrategy') | Options for Different Caching Strategies<br/> |

| Delegates | |
| :--- | :--- |
| [CacheLogicImpl_C.Del_ComputeValues(int, int)](CacheLogicImpl_C_Del_ComputeValues_2KXvqMzBvK+ybgdh6RnoaQ.md 'BoSSS.Foundation.Caching.CacheLogicImpl_C.Del_ComputeValues(int, int)') | Implementers should override this method for the computation of<br/>values which are not in the cache.<br/> |
