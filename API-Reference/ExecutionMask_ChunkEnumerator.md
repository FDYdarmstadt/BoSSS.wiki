#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[ExecutionMask](ExecutionMask.md 'BoSSS.Foundation.Grid.ExecutionMask')
## ExecutionMask.ChunkEnumerator Class
Enumerates over the execution mask, one [Chunk](Chunk.md 'BoSSS.Foundation.Grid.Chunk') at a  
time  
```csharp
private class ExecutionMask.ChunkEnumerator :
System.Collections.Generic.IEnumerator<BoSSS.Foundation.Grid.Chunk>,
System.IDisposable,
System.Collections.IEnumerator
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; ChunkEnumerator  

Implements [System.Collections.Generic.IEnumerator&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerator-1 'System.Collections.Generic.IEnumerator`1')[Chunk](Chunk.md 'BoSSS.Foundation.Grid.Chunk')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerator-1 'System.Collections.Generic.IEnumerator`1'), [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable'), [System.Collections.IEnumerator](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.IEnumerator 'System.Collections.IEnumerator')  

| Constructors | |
| :--- | :--- |
| [ChunkEnumerator(ExecutionMask)](ExecutionMask_ChunkEnumerator__ctor_PquGiZ9+0Qn5zv+X6tlMAA.md 'BoSSS.Foundation.Grid.ExecutionMask.ChunkEnumerator.ChunkEnumerator(BoSSS.Foundation.Grid.ExecutionMask)') | Creates a new enumerator<br/> |

| Fields | |
| :--- | :--- |
| [cnt](ExecutionMask_ChunkEnumerator_cnt.md 'BoSSS.Foundation.Grid.ExecutionMask.ChunkEnumerator.cnt') | Counter into [owner](ExecutionMask_ChunkEnumerator_owner.md 'BoSSS.Foundation.Grid.ExecutionMask.ChunkEnumerator.owner').[Sequence](ExecutionMask_Sequence.md 'BoSSS.Foundation.Grid.ExecutionMask.Sequence') |
| [curr](ExecutionMask_ChunkEnumerator_curr.md 'BoSSS.Foundation.Grid.ExecutionMask.ChunkEnumerator.curr') | [Current](ExecutionMask_ChunkEnumerator_Current.md 'BoSSS.Foundation.Grid.ExecutionMask.ChunkEnumerator.Current') |
| [owner](ExecutionMask_ChunkEnumerator_owner.md 'BoSSS.Foundation.Grid.ExecutionMask.ChunkEnumerator.owner') | The creator of this enumerator<br/> |

| Properties | |
| :--- | :--- |
| [Current](ExecutionMask_ChunkEnumerator_Current.md 'BoSSS.Foundation.Grid.ExecutionMask.ChunkEnumerator.Current') | The current chunk<br/> |

| Methods | |
| :--- | :--- |
| [Dispose()](ExecutionMask_ChunkEnumerator_Dispose().md 'BoSSS.Foundation.Grid.ExecutionMask.ChunkEnumerator.Dispose()') | Empty<br/> |
| [MoveNext()](ExecutionMask_ChunkEnumerator_MoveNext().md 'BoSSS.Foundation.Grid.ExecutionMask.ChunkEnumerator.MoveNext()') | Advances to the next chunk in [owner](ExecutionMask_ChunkEnumerator_owner.md 'BoSSS.Foundation.Grid.ExecutionMask.ChunkEnumerator.owner').Sequence<br/> |
| [Reset()](ExecutionMask_ChunkEnumerator_Reset().md 'BoSSS.Foundation.Grid.ExecutionMask.ChunkEnumerator.Reset()') | Returns to the first chunk<br/> |

| Explicit Interface Implementations | |
| :--- | :--- |
| [System.Collections.IEnumerator.Current](ExecutionMask_ChunkEnumerator_System_Collections_IEnumerator_Current.md 'BoSSS.Foundation.Grid.ExecutionMask.ChunkEnumerator.System.Collections.IEnumerator.Current') | Returns the current chunk<br/> |
