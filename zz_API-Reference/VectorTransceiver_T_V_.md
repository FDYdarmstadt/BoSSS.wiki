#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Comm](BoSSS_Foundation_Comm.md 'BoSSS.Foundation.Comm')
## VectorTransceiver&lt;T,V&gt; Class
transceiver for an arbitrary vector  
```csharp
public class VectorTransceiver<T,V>
    where T : System.Collections.Generic.IList<V>
    where V : struct
```
#### Type parameters
<a name='BoSSS_Foundation_Comm_VectorTransceiver_T_V__T'></a>
`T`  
vector/array
  
<a name='BoSSS_Foundation_Comm_VectorTransceiver_T_V__V'></a>
`V`  
item type
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; VectorTransceiver&lt;T,V&gt;  

| Constructors | |
| :--- | :--- |
| [VectorTransceiver(IGridData, T, int)](VectorTransceiver_T_V___ctor_aOHefqVHUfKGGdPxCYHn2A.md 'BoSSS.Foundation.Comm.VectorTransceiver&lt;T,V&gt;.VectorTransceiver(BoSSS.Foundation.Grid.IGridData, T, int)') | ctor.<br/> |

| Methods | |
| :--- | :--- |
| [CheckItemTypeRecursive(Type)](VectorTransceiver_T_V__CheckItemTypeRecursive_z4G9aFEJLolNsX373viuUg.md 'BoSSS.Foundation.Comm.VectorTransceiver&lt;T,V&gt;.CheckItemTypeRecursive(System.Type)') | throws an exception if any member of [t](VectorTransceiver_T_V__CheckItemTypeRecursive_z4G9aFEJLolNsX373viuUg.md#BoSSS_Foundation_Comm_VectorTransceiver_T_V__CheckItemTypeRecursive(System_Type)_t 'BoSSS.Foundation.Comm.VectorTransceiver&lt;T,V&gt;.CheckItemTypeRecursive(System.Type).t')<br/>is not suited for transport over the network (e.g. pointers);<br/> |
| [TransceiveFinish()](VectorTransceiver_T_V__TransceiveFinish().md 'BoSSS.Foundation.Comm.VectorTransceiver&lt;T,V&gt;.TransceiveFinish()') | blocks until the send/receive - processes started by [TransceiveStartImReturn()](VectorTransceiver_T_V__TransceiveStartImReturn().md 'BoSSS.Foundation.Comm.VectorTransceiver&lt;T,V&gt;.TransceiveStartImReturn()')<br/>are complete and returns;<br/> |
| [TransceiveStartImReturn()](VectorTransceiver_T_V__TransceiveStartImReturn().md 'BoSSS.Foundation.Comm.VectorTransceiver&lt;T,V&gt;.TransceiveStartImReturn()') | initiates the send/receive - processes and returns immediately;<br/>Every call of this method must be matched by a later call to [TransceiveFinish()](VectorTransceiver_T_V__TransceiveFinish().md 'BoSSS.Foundation.Comm.VectorTransceiver&lt;T,V&gt;.TransceiveFinish()');<br/> |
