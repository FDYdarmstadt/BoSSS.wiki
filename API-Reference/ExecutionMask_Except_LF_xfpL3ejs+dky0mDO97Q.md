#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[ExecutionMask](ExecutionMask.md 'BoSSS.Foundation.Grid.ExecutionMask')
## ExecutionMask.Except&lt;T&gt;(T) Method
Creates an execution mask which only contains elements that are  
included in this mask but not in [otherMask](ExecutionMask_Except_LF_xfpL3ejs+dky0mDO97Q.md#BoSSS_Foundation_Grid_ExecutionMask_Except_T_(T)_otherMask 'BoSSS.Foundation.Grid.ExecutionMask.Except&lt;T&gt;(T).otherMask'),  
```csharp
public T Except<T>(T otherMask)
    where T : BoSSS.Foundation.Grid.ExecutionMask;
```
#### Type parameters
<a name='BoSSS_Foundation_Grid_ExecutionMask_Except_T_(T)_T'></a>
`T`  
  
#### Parameters
<a name='BoSSS_Foundation_Grid_ExecutionMask_Except_T_(T)_otherMask'></a>
`otherMask` [T](ExecutionMask_Except_LF_xfpL3ejs+dky0mDO97Q.md#BoSSS_Foundation_Grid_ExecutionMask_Except_T_(T)_T 'BoSSS.Foundation.Grid.ExecutionMask.Except&lt;T&gt;(T).T')  
The mask containing the elements to exclude  
  
#### Returns
[T](ExecutionMask_Except_LF_xfpL3ejs+dky0mDO97Q.md#BoSSS_Foundation_Grid_ExecutionMask_Except_T_(T)_T 'BoSSS.Foundation.Grid.ExecutionMask.Except&lt;T&gt;(T).T')  
A new execution mask representing  
\f$ \mathrm{this} \setminus \mathrm{otherMask}\f$   
