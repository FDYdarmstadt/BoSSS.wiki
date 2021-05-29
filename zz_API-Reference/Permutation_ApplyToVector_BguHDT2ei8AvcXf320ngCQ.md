#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Comm](BoSSS_Foundation_Comm.md 'BoSSS.Foundation.Comm').[Permutation](Permutation.md 'BoSSS.Foundation.Comm.Permutation')
## Permutation.ApplyToVector&lt;I&gt;(IList&lt;I&gt;, IList&lt;I&gt;) Method
Resorts a vector according to this permutation, i.e. the  
<em>j</em>-th item of the input vector is copied to the  
[Values](Permutation_Values.md 'BoSSS.Foundation.Comm.Permutation.Values')[j]-th entry of the output vector.  
```csharp
public void ApplyToVector<I>(System.Collections.Generic.IList<I> input, System.Collections.Generic.IList<I> output);
```
#### Type parameters
<a name='BoSSS_Foundation_Comm_Permutation_ApplyToVector_I_(System_Collections_Generic_IList_I__System_Collections_Generic_IList_I_)_I'></a>
`I`  
  
#### Parameters
<a name='BoSSS_Foundation_Comm_Permutation_ApplyToVector_I_(System_Collections_Generic_IList_I__System_Collections_Generic_IList_I_)_input'></a>
`input` [System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[I](Permutation_ApplyToVector_BguHDT2ei8AvcXf320ngCQ.md#BoSSS_Foundation_Comm_Permutation_ApplyToVector_I_(System_Collections_Generic_IList_I__System_Collections_Generic_IList_I_)_I 'BoSSS.Foundation.Comm.Permutation.ApplyToVector&lt;I&gt;(System.Collections.Generic.IList&lt;I&gt;, System.Collections.Generic.IList&lt;I&gt;).I')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
Input vector, length must be equal to the length of this permutation, unchanged on exit.  
  
<a name='BoSSS_Foundation_Comm_Permutation_ApplyToVector_I_(System_Collections_Generic_IList_I__System_Collections_Generic_IList_I_)_output'></a>
`output` [System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[I](Permutation_ApplyToVector_BguHDT2ei8AvcXf320ngCQ.md#BoSSS_Foundation_Comm_Permutation_ApplyToVector_I_(System_Collections_Generic_IList_I__System_Collections_Generic_IList_I_)_I 'BoSSS.Foundation.Comm.Permutation.ApplyToVector&lt;I&gt;(System.Collections.Generic.IList&lt;I&gt;, System.Collections.Generic.IList&lt;I&gt;).I')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
On exit, [output](Permutation_ApplyToVector_BguHDT2ei8AvcXf320ngCQ.md#BoSSS_Foundation_Comm_Permutation_ApplyToVector_I_(System_Collections_Generic_IList_I__System_Collections_Generic_IList_I_)_output 'BoSSS.Foundation.Comm.Permutation.ApplyToVector&lt;I&gt;(System.Collections.Generic.IList&lt;I&gt;, System.Collections.Generic.IList&lt;I&gt;).output')[[Values](Permutation_Values.md 'BoSSS.Foundation.Comm.Permutation.Values')[j]] = [input](Permutation_ApplyToVector_BguHDT2ei8AvcXf320ngCQ.md#BoSSS_Foundation_Comm_Permutation_ApplyToVector_I_(System_Collections_Generic_IList_I__System_Collections_Generic_IList_I_)_input 'BoSSS.Foundation.Comm.Permutation.ApplyToVector&lt;I&gt;(System.Collections.Generic.IList&lt;I&gt;, System.Collections.Generic.IList&lt;I&gt;).input')[j]  
  
