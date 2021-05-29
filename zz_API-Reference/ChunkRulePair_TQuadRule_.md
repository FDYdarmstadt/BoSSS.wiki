#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature')
## ChunkRulePair&lt;TQuadRule&gt; Class
Represents an immutable tuple of a chunk and an associated quad rule.  
```csharp
public class ChunkRulePair<TQuadRule> :
BoSSS.Foundation.Quadrature.IChunkRulePair<TQuadRule>
    where TQuadRule : BoSSS.Foundation.Quadrature.QuadRule
```
#### Type parameters
<a name='BoSSS_Foundation_Quadrature_ChunkRulePair_TQuadRule__TQuadRule'></a>
`TQuadRule`  
The type of quadrature rule to be represented  
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; ChunkRulePair&lt;TQuadRule&gt;  

Implements [BoSSS.Foundation.Quadrature.IChunkRulePair&lt;](IChunkRulePair_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IChunkRulePair&lt;TQuadRule&gt;')[TQuadRule](ChunkRulePair_TQuadRule_.md#BoSSS_Foundation_Quadrature_ChunkRulePair_TQuadRule__TQuadRule 'BoSSS.Foundation.Quadrature.ChunkRulePair&lt;TQuadRule&gt;.TQuadRule')[&gt;](IChunkRulePair_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IChunkRulePair&lt;TQuadRule&gt;')  

| Constructors | |
| :--- | :--- |
| [ChunkRulePair(Chunk, TQuadRule)](ChunkRulePair_TQuadRule___ctor_ZoM2LmHRWPMZm_LIAtApHw.md 'BoSSS.Foundation.Quadrature.ChunkRulePair&lt;TQuadRule&gt;.ChunkRulePair(BoSSS.Foundation.Grid.Chunk, TQuadRule)') | Just stores the given values<br/> |
| [ChunkRulePair(IChunkRulePair&lt;TQuadRule&gt;)](ChunkRulePair_TQuadRule___ctor_a2Ki5nrG9_s7EfR4txf4_Q.md 'BoSSS.Foundation.Quadrature.ChunkRulePair&lt;TQuadRule&gt;.ChunkRulePair(BoSSS.Foundation.Quadrature.IChunkRulePair&lt;TQuadRule&gt;)') | Half-Shallow Clone<br/> |

| Properties | |
| :--- | :--- |
| [Chunk](ChunkRulePair_TQuadRule__Chunk.md 'BoSSS.Foundation.Quadrature.ChunkRulePair&lt;TQuadRule&gt;.Chunk') | [Chunk](IChunkRulePair_TQuadRule__Chunk.md 'BoSSS.Foundation.Quadrature.IChunkRulePair&lt;TQuadRule&gt;.Chunk') |
| [Rule](ChunkRulePair_TQuadRule__Rule.md 'BoSSS.Foundation.Quadrature.ChunkRulePair&lt;TQuadRule&gt;.Rule') | [Rule](IChunkRulePair_TQuadRule__Rule.md 'BoSSS.Foundation.Quadrature.IChunkRulePair&lt;TQuadRule&gt;.Rule') |
