#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Comm](BoSSS_Foundation_Comm.md 'BoSSS.Foundation.Comm').[Permutation](Permutation.md 'BoSSS.Foundation.Comm.Permutation')
## Permutation.EvaluatePermutation&lt;T1,T2&gt;(T1, T2) Method
parallel evaluator; For arguments which are not stored on this process,  
other processes are asked.  
```csharp
public void EvaluatePermutation<T1,T2>(T1 Keys, T2 Result)
    where T1 : System.Collections.Generic.IList<long>
    where T2 : System.Collections.Generic.IList<long>;
```
#### Type parameters
<a name='BoSSS_Foundation_Comm_Permutation_EvaluatePermutation_T1_T2_(T1_T2)_T1'></a>
`T1`  
  
<a name='BoSSS_Foundation_Comm_Permutation_EvaluatePermutation_T1_T2_(T1_T2)_T2'></a>
`T2`  
  
#### Parameters
<a name='BoSSS_Foundation_Comm_Permutation_EvaluatePermutation_T1_T2_(T1_T2)_Keys'></a>
`Keys` [T1](Permutation_EvaluatePermutation_eGT9x+Is9D7e6OvUtb2tXw.md#BoSSS_Foundation_Comm_Permutation_EvaluatePermutation_T1_T2_(T1_T2)_T1 'BoSSS.Foundation.Comm.Permutation.EvaluatePermutation&lt;T1,T2&gt;(T1, T2).T1')  
input; indices at which the permutation should be evaluated;
  
<a name='BoSSS_Foundation_Comm_Permutation_EvaluatePermutation_T1_T2_(T1_T2)_Result'></a>
`Result` [T2](Permutation_EvaluatePermutation_eGT9x+Is9D7e6OvUtb2tXw.md#BoSSS_Foundation_Comm_Permutation_EvaluatePermutation_T1_T2_(T1_T2)_T2 'BoSSS.Foundation.Comm.Permutation.EvaluatePermutation&lt;T1,T2&gt;(T1, T2).T2')  
output; the i-th entry is the value of the permutation for index   
[Keys](Permutation_EvaluatePermutation_eGT9x+Is9D7e6OvUtb2tXw.md#BoSSS_Foundation_Comm_Permutation_EvaluatePermutation_T1_T2_(T1_T2)_Keys 'BoSSS.Foundation.Comm.Permutation.EvaluatePermutation&lt;T1,T2&gt;(T1, T2).Keys')[i];  
  
