#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid')
## Chunk Struct
One chunk of a execution mask (see [ExecutionMask](ExecutionMask.md 'BoSSS.Foundation.Grid.ExecutionMask'));  
```csharp
public struct Chunk :
System.IEquatable<BoSSS.Foundation.Grid.Chunk>
```

Implements [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[Chunk](Chunk.md 'BoSSS.Foundation.Grid.Chunk')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')  

| Fields | |
| :--- | :--- |
| [i0](Chunk_i0.md 'BoSSS.Foundation.Grid.Chunk.i0') | local element (cell or edge) index at which the integration <br/>should start;<br/> |
| [Len](Chunk_Len.md 'BoSSS.Foundation.Grid.Chunk.Len') | number of elements (cells or edges) to perform quadrature<br/>on;<br/> |

| Properties | |
| :--- | :--- |
| [Elements](Chunk_Elements.md 'BoSSS.Foundation.Grid.Chunk.Elements') | Enumeration of all element indices contained in this chunk<br/> |
| [JE](Chunk_JE.md 'BoSSS.Foundation.Grid.Chunk.JE') | sum of [i0](Chunk_i0.md 'BoSSS.Foundation.Grid.Chunk.i0') and [Len](Chunk_Len.md 'BoSSS.Foundation.Grid.Chunk.Len').<br/> |

| Methods | |
| :--- | :--- |
| [Equals(Chunk)](Chunk_Equals_QCw_s_Q+Qizq41tR3N0wAA.md 'BoSSS.Foundation.Grid.Chunk.Equals(BoSSS.Foundation.Grid.Chunk)') | Checks whether this chunk is equal to the given chunk by comparing<br/>[i0](Chunk_i0.md 'BoSSS.Foundation.Grid.Chunk.i0') and [Len](Chunk_Len.md 'BoSSS.Foundation.Grid.Chunk.Len').<br/> |
| [Equals(object)](Chunk_Equals_UiNcDOmPTnXPKNte7yu2Rg.md 'BoSSS.Foundation.Grid.Chunk.Equals(object)') | See [Equals(Chunk)](Chunk_Equals_QCw_s_Q+Qizq41tR3N0wAA.md 'BoSSS.Foundation.Grid.Chunk.Equals(BoSSS.Foundation.Grid.Chunk)') |
| [GetHashCode()](Chunk_GetHashCode().md 'BoSSS.Foundation.Grid.Chunk.GetHashCode()') | Builds a hash based on [i0](Chunk_i0.md 'BoSSS.Foundation.Grid.Chunk.i0') and [Len](Chunk_Len.md 'BoSSS.Foundation.Grid.Chunk.Len') |
| [GetSingleElementChunk(int)](Chunk_GetSingleElementChunk_ZnqcI6RCP5qNfgdBMNB9Uw.md 'BoSSS.Foundation.Grid.Chunk.GetSingleElementChunk(int)') | Creates a chunk of length 1.<br/> |
