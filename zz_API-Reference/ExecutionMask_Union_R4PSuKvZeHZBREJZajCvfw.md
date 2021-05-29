#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[ExecutionMask](ExecutionMask.md 'BoSSS.Foundation.Grid.ExecutionMask')
## ExecutionMask.Union&lt;T&gt;(T) Method
Creates an execution mask which only contains elements that are  
included in this mask OR in the given mask  
[otherMask](ExecutionMask_Union_R4PSuKvZeHZBREJZajCvfw.md#BoSSS_Foundation_Grid_ExecutionMask_Union_T_(T)_otherMask 'BoSSS.Foundation.Grid.ExecutionMask.Union&lt;T&gt;(T).otherMask').  
```csharp
public T Union<T>(T otherMask)
    where T : BoSSS.Foundation.Grid.ExecutionMask;
```
#### Type parameters
<a name='BoSSS_Foundation_Grid_ExecutionMask_Union_T_(T)_T'></a>
`T`  
  
#### Parameters
<a name='BoSSS_Foundation_Grid_ExecutionMask_Union_T_(T)_otherMask'></a>
`otherMask` [T](ExecutionMask_Union_R4PSuKvZeHZBREJZajCvfw.md#BoSSS_Foundation_Grid_ExecutionMask_Union_T_(T)_T 'BoSSS.Foundation.Grid.ExecutionMask.Union&lt;T&gt;(T).T')  
The mask to union this mask with  
  
#### Returns
[T](ExecutionMask_Union_R4PSuKvZeHZBREJZajCvfw.md#BoSSS_Foundation_Grid_ExecutionMask_Union_T_(T)_T 'BoSSS.Foundation.Grid.ExecutionMask.Union&lt;T&gt;(T).T')  
A new execution mask representing  
\f$ \mathrm{this} \cup \mathrm{otherMask}\f$   
