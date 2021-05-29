#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Comm](BoSSS_Foundation_Comm.md 'BoSSS.Foundation.Comm').[Permutation](Permutation.md 'BoSSS.Foundation.Comm.Permutation')
## Permutation.ApplyToVector&lt;I&gt;(IList&lt;I&gt;, IList&lt;I&gt;, IPartitioning) Method
Resorts a vector according to this permutation, i.e. the  
<em>j</em>-th item of the input vector is copied to the  
[Values](Permutation_Values.md 'BoSSS.Foundation.Comm.Permutation.Values')[j]-th entry of the output vector.  
```csharp
public void ApplyToVector<I>(System.Collections.Generic.IList<I> input, System.Collections.Generic.IList<I> output, ilPSP.IPartitioning outputPartitioning);
```
#### Type parameters
<a name='BoSSS_Foundation_Comm_Permutation_ApplyToVector_I_(System_Collections_Generic_IList_I__System_Collections_Generic_IList_I__ilPSP_IPartitioning)_I'></a>
`I`  
  
#### Parameters
<a name='BoSSS_Foundation_Comm_Permutation_ApplyToVector_I_(System_Collections_Generic_IList_I__System_Collections_Generic_IList_I__ilPSP_IPartitioning)_input'></a>
`input` [System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[I](Permutation_ApplyToVector_aIPvFALN9lPOGUJuMdMyJQ.md#BoSSS_Foundation_Comm_Permutation_ApplyToVector_I_(System_Collections_Generic_IList_I__System_Collections_Generic_IList_I__ilPSP_IPartitioning)_I 'BoSSS.Foundation.Comm.Permutation.ApplyToVector&lt;I&gt;(System.Collections.Generic.IList&lt;I&gt;, System.Collections.Generic.IList&lt;I&gt;, ilPSP.IPartitioning).I')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
Input vector, length must be equal to the length of this permutation, unchanged on exit.  
  
<a name='BoSSS_Foundation_Comm_Permutation_ApplyToVector_I_(System_Collections_Generic_IList_I__System_Collections_Generic_IList_I__ilPSP_IPartitioning)_output'></a>
`output` [System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[I](Permutation_ApplyToVector_aIPvFALN9lPOGUJuMdMyJQ.md#BoSSS_Foundation_Comm_Permutation_ApplyToVector_I_(System_Collections_Generic_IList_I__System_Collections_Generic_IList_I__ilPSP_IPartitioning)_I 'BoSSS.Foundation.Comm.Permutation.ApplyToVector&lt;I&gt;(System.Collections.Generic.IList&lt;I&gt;, System.Collections.Generic.IList&lt;I&gt;, ilPSP.IPartitioning).I')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
On exit, [output](Permutation_ApplyToVector_aIPvFALN9lPOGUJuMdMyJQ.md#BoSSS_Foundation_Comm_Permutation_ApplyToVector_I_(System_Collections_Generic_IList_I__System_Collections_Generic_IList_I__ilPSP_IPartitioning)_output 'BoSSS.Foundation.Comm.Permutation.ApplyToVector&lt;I&gt;(System.Collections.Generic.IList&lt;I&gt;, System.Collections.Generic.IList&lt;I&gt;, ilPSP.IPartitioning).output')[[Values](Permutation_Values.md 'BoSSS.Foundation.Comm.Permutation.Values')[j]] = [input](Permutation_ApplyToVector_aIPvFALN9lPOGUJuMdMyJQ.md#BoSSS_Foundation_Comm_Permutation_ApplyToVector_I_(System_Collections_Generic_IList_I__System_Collections_Generic_IList_I__ilPSP_IPartitioning)_input 'BoSSS.Foundation.Comm.Permutation.ApplyToVector&lt;I&gt;(System.Collections.Generic.IList&lt;I&gt;, System.Collections.Generic.IList&lt;I&gt;, ilPSP.IPartitioning).input')[j]  
  
<a name='BoSSS_Foundation_Comm_Permutation_ApplyToVector_I_(System_Collections_Generic_IList_I__System_Collections_Generic_IList_I__ilPSP_IPartitioning)_outputPartitioning'></a>
`outputPartitioning` [ilPSP.IPartitioning](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.IPartitioning 'ilPSP.IPartitioning')  
  
