#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[CompositeQuadRule&lt;TQuadRule&gt;](CompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;')
## CompositeQuadRule&lt;TQuadRule&gt;.Merge(CompositeQuadRule&lt;TQuadRule&gt;, CompositeQuadRule&lt;TQuadRule&gt;) Method
Merges two quadrature rules into one. If for one quadrature item  
[A](CompositeQuadRule_TQuadRule__Merge_BgwloDR4iSBCRr4RqZAysg.md#BoSSS_Foundation_Quadrature_CompositeQuadRule_TQuadRule__Merge(BoSSS_Foundation_Quadrature_CompositeQuadRule_TQuadRule__BoSSS_Foundation_Quadrature_CompositeQuadRule_TQuadRule_)_A 'BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;.Merge(BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;, BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;).A') and [B](CompositeQuadRule_TQuadRule__Merge_BgwloDR4iSBCRr4RqZAysg.md#BoSSS_Foundation_Quadrature_CompositeQuadRule_TQuadRule__Merge(BoSSS_Foundation_Quadrature_CompositeQuadRule_TQuadRule__BoSSS_Foundation_Quadrature_CompositeQuadRule_TQuadRule_)_B 'BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;.Merge(BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;, BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;).B') both define quadrature  
rules, it will always be the one from [B](CompositeQuadRule_TQuadRule__Merge_BgwloDR4iSBCRr4RqZAysg.md#BoSSS_Foundation_Quadrature_CompositeQuadRule_TQuadRule__Merge(BoSSS_Foundation_Quadrature_CompositeQuadRule_TQuadRule__BoSSS_Foundation_Quadrature_CompositeQuadRule_TQuadRule_)_B 'BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;.Merge(BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;, BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;).B') that ends  
up in the result.   
```csharp
public static BoSSS.Foundation.Quadrature.CompositeQuadRule<TQuadRule> Merge(BoSSS.Foundation.Quadrature.CompositeQuadRule<TQuadRule> A, BoSSS.Foundation.Quadrature.CompositeQuadRule<TQuadRule> B);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_CompositeQuadRule_TQuadRule__Merge(BoSSS_Foundation_Quadrature_CompositeQuadRule_TQuadRule__BoSSS_Foundation_Quadrature_CompositeQuadRule_TQuadRule_)_A'></a>
`A` [BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;](CompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;')[TQuadRule](CompositeQuadRule_TQuadRule_.md#BoSSS_Foundation_Quadrature_CompositeQuadRule_TQuadRule__TQuadRule 'BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;.TQuadRule')[&gt;](CompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;')  
The inferior quadrature rule (i.e., is dominated by  
[B](CompositeQuadRule_TQuadRule__Merge_BgwloDR4iSBCRr4RqZAysg.md#BoSSS_Foundation_Quadrature_CompositeQuadRule_TQuadRule__Merge(BoSSS_Foundation_Quadrature_CompositeQuadRule_TQuadRule__BoSSS_Foundation_Quadrature_CompositeQuadRule_TQuadRule_)_B 'BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;.Merge(BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;, BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;).B') in case of conflicts)  
  
<a name='BoSSS_Foundation_Quadrature_CompositeQuadRule_TQuadRule__Merge(BoSSS_Foundation_Quadrature_CompositeQuadRule_TQuadRule__BoSSS_Foundation_Quadrature_CompositeQuadRule_TQuadRule_)_B'></a>
`B` [BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;](CompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;')[TQuadRule](CompositeQuadRule_TQuadRule_.md#BoSSS_Foundation_Quadrature_CompositeQuadRule_TQuadRule__TQuadRule 'BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;.TQuadRule')[&gt;](CompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;')  
The dominant quadrature rule  
  
#### Returns
[BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;](CompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;')[TQuadRule](CompositeQuadRule_TQuadRule_.md#BoSSS_Foundation_Quadrature_CompositeQuadRule_TQuadRule__TQuadRule 'BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;.TQuadRule')[&gt;](CompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;')  
A merged quadrature rule  
