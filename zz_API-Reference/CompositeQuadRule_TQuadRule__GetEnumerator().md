#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[CompositeQuadRule&lt;TQuadRule&gt;](CompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;')
## CompositeQuadRule&lt;TQuadRule&gt;.GetEnumerator() Method
Defines the actual mapping of the integration sub-domains to the  
respective quadrature rules.  
```csharp
public System.Collections.Generic.IEnumerator<BoSSS.Foundation.Quadrature.IChunkRulePair<TQuadRule>> GetEnumerator();
```
#### Returns
[System.Collections.Generic.IEnumerator&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerator-1 'System.Collections.Generic.IEnumerator`1')[BoSSS.Foundation.Quadrature.IChunkRulePair&lt;](IChunkRulePair_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IChunkRulePair&lt;TQuadRule&gt;')[TQuadRule](CompositeQuadRule_TQuadRule_.md#BoSSS_Foundation_Quadrature_CompositeQuadRule_TQuadRule__TQuadRule 'BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;.TQuadRule')[&gt;](IChunkRulePair_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IChunkRulePair&lt;TQuadRule&gt;')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerator-1 'System.Collections.Generic.IEnumerator`1')  
An enumerator over all pairs of chunks of the integration domain  
and the associated quadrature rules.  

Implements [GetEnumerator()](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1.GetEnumerator 'System.Collections.Generic.IEnumerable`1.GetEnumerator'), [GetEnumerator()](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.IEnumerable.GetEnumerator 'System.Collections.IEnumerable.GetEnumerator')  
