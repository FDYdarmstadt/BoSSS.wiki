#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[ExecutionMask](ExecutionMask.md 'BoSSS.Foundation.Grid.ExecutionMask')
## ExecutionMask.Intersect&lt;T&gt;(T, T) Method
Creates an execution mask that is the intersection of two masks;  
```csharp
public static T Intersect<T>(T maskA, T maskB)
    where T : BoSSS.Foundation.Grid.ExecutionMask;
```
#### Type parameters
<a name='BoSSS_Foundation_Grid_ExecutionMask_Intersect_T_(T_T)_T'></a>
`T`  
  
#### Parameters
<a name='BoSSS_Foundation_Grid_ExecutionMask_Intersect_T_(T_T)_maskA'></a>
`maskA` [T](ExecutionMask_Intersect_4Yd9PFlrcgx7hmxZVkN2yQ.md#BoSSS_Foundation_Grid_ExecutionMask_Intersect_T_(T_T)_T 'BoSSS.Foundation.Grid.ExecutionMask.Intersect&lt;T&gt;(T, T).T')  
1st operand
  
<a name='BoSSS_Foundation_Grid_ExecutionMask_Intersect_T_(T_T)_maskB'></a>
`maskB` [T](ExecutionMask_Intersect_4Yd9PFlrcgx7hmxZVkN2yQ.md#BoSSS_Foundation_Grid_ExecutionMask_Intersect_T_(T_T)_T 'BoSSS.Foundation.Grid.ExecutionMask.Intersect&lt;T&gt;(T, T).T')  
2nd operand
  
#### Returns
[T](ExecutionMask_Intersect_4Yd9PFlrcgx7hmxZVkN2yQ.md#BoSSS_Foundation_Grid_ExecutionMask_Intersect_T_(T_T)_T 'BoSSS.Foundation.Grid.ExecutionMask.Intersect&lt;T&gt;(T, T).T')  
the intersection (logical OR) of [maskA](ExecutionMask_Intersect_4Yd9PFlrcgx7hmxZVkN2yQ.md#BoSSS_Foundation_Grid_ExecutionMask_Intersect_T_(T_T)_maskA 'BoSSS.Foundation.Grid.ExecutionMask.Intersect&lt;T&gt;(T, T).maskA') and [maskB](ExecutionMask_Intersect_4Yd9PFlrcgx7hmxZVkN2yQ.md#BoSSS_Foundation_Grid_ExecutionMask_Intersect_T_(T_T)_maskB 'BoSSS.Foundation.Grid.ExecutionMask.Intersect&lt;T&gt;(T, T).maskB')
