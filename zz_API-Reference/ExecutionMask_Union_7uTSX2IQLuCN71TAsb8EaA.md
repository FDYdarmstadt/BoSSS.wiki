#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[ExecutionMask](ExecutionMask.md 'BoSSS.Foundation.Grid.ExecutionMask')
## ExecutionMask.Union&lt;T&gt;(T, T) Method
Creates an execution mask that is the union of two masks;  
```csharp
public static T Union<T>(T maskA, T maskB)
    where T : BoSSS.Foundation.Grid.ExecutionMask;
```
#### Type parameters
<a name='BoSSS_Foundation_Grid_ExecutionMask_Union_T_(T_T)_T'></a>
`T`  
  
#### Parameters
<a name='BoSSS_Foundation_Grid_ExecutionMask_Union_T_(T_T)_maskA'></a>
`maskA` [T](ExecutionMask_Union_7uTSX2IQLuCN71TAsb8EaA.md#BoSSS_Foundation_Grid_ExecutionMask_Union_T_(T_T)_T 'BoSSS.Foundation.Grid.ExecutionMask.Union&lt;T&gt;(T, T).T')  
1st operand
  
<a name='BoSSS_Foundation_Grid_ExecutionMask_Union_T_(T_T)_maskB'></a>
`maskB` [T](ExecutionMask_Union_7uTSX2IQLuCN71TAsb8EaA.md#BoSSS_Foundation_Grid_ExecutionMask_Union_T_(T_T)_T 'BoSSS.Foundation.Grid.ExecutionMask.Union&lt;T&gt;(T, T).T')  
2nd operand
  
#### Returns
[T](ExecutionMask_Union_7uTSX2IQLuCN71TAsb8EaA.md#BoSSS_Foundation_Grid_ExecutionMask_Union_T_(T_T)_T 'BoSSS.Foundation.Grid.ExecutionMask.Union&lt;T&gt;(T, T).T')  
the union (logical OR) of [maskA](ExecutionMask_Union_7uTSX2IQLuCN71TAsb8EaA.md#BoSSS_Foundation_Grid_ExecutionMask_Union_T_(T_T)_maskA 'BoSSS.Foundation.Grid.ExecutionMask.Union&lt;T&gt;(T, T).maskA') and [maskB](ExecutionMask_Union_7uTSX2IQLuCN71TAsb8EaA.md#BoSSS_Foundation_Grid_ExecutionMask_Union_T_(T_T)_maskB 'BoSSS.Foundation.Grid.ExecutionMask.Union&lt;T&gt;(T, T).maskB')
