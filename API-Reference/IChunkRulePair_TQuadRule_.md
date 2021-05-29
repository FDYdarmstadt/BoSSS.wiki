#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature')
## IChunkRulePair&lt;TQuadRule&gt; Interface
A tuple consisting of a chunk (a subset of a domain of integration) and  
an associated quadrature rule.  
```csharp
public interface IChunkRulePair<out TQuadRule>
    where TQuadRule : BoSSS.Foundation.Quadrature.QuadRule
```
#### Type parameters
<a name='BoSSS_Foundation_Quadrature_IChunkRulePair_TQuadRule__TQuadRule'></a>
`TQuadRule`  
The type of the quadrature rule  
  

Derived  
&#8627; [ChunkRulePair&lt;TQuadRule&gt;](ChunkRulePair_TQuadRule_.md 'BoSSS.Foundation.Quadrature.ChunkRulePair&lt;TQuadRule&gt;')  
### Remarks
Introduced since [System.Collections.Generic.KeyValuePair&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.KeyValuePair-2 'System.Collections.Generic.KeyValuePair`2') is not covariant in  
the type parameter T.  

| Properties | |
| :--- | :--- |
| [Chunk](IChunkRulePair_TQuadRule__Chunk.md 'BoSSS.Foundation.Quadrature.IChunkRulePair&lt;TQuadRule&gt;.Chunk') | A chunk of integration elements.<br/> |
| [Rule](IChunkRulePair_TQuadRule__Rule.md 'BoSSS.Foundation.Quadrature.IChunkRulePair&lt;TQuadRule&gt;.Rule') | A quadrature rule valid for all elements of .<br/> |
