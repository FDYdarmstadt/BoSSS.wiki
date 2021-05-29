#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature')
## ICompositeQuadRule&lt;TQuadRule&gt; Interface
Implementations of this interface describe which quadrature rule should  
be used at which quadrature item (cell or edge).  
```csharp
public interface ICompositeQuadRule<out TQuadRule> :
System.Collections.Generic.IEnumerable<BoSSS.Foundation.Quadrature.IChunkRulePair<TQuadRule>>,
System.Collections.IEnumerable
    where TQuadRule : BoSSS.Foundation.Quadrature.QuadRule
```
#### Type parameters
<a name='BoSSS_Foundation_Quadrature_ICompositeQuadRule_TQuadRule__TQuadRule'></a>
`TQuadRule`  
  

Derived  
&#8627; [CompositeQuadRule&lt;TQuadRule&gt;](CompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;')  

Implements [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[BoSSS.Foundation.Quadrature.IChunkRulePair&lt;](IChunkRulePair_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IChunkRulePair&lt;TQuadRule&gt;')[TQuadRule](ICompositeQuadRule_TQuadRule_.md#BoSSS_Foundation_Quadrature_ICompositeQuadRule_TQuadRule__TQuadRule 'BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;TQuadRule&gt;.TQuadRule')[&gt;](IChunkRulePair_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IChunkRulePair&lt;TQuadRule&gt;')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1'), [System.Collections.IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.IEnumerable 'System.Collections.IEnumerable')  

| Properties | |
| :--- | :--- |
| [NumberOfItems](ICompositeQuadRule_TQuadRule__NumberOfItems.md 'BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;TQuadRule&gt;.NumberOfItems') | The number of quadrature items (cells or edges)<br/> |
