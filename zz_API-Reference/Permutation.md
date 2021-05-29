#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Comm](BoSSS_Foundation_Comm.md 'BoSSS.Foundation.Comm')
## Permutation Class
An MPI-parallel data structure to store permutations.  
```csharp
public sealed class Permutation :
System.ICloneable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Permutation  

Implements [System.ICloneable](https://docs.microsoft.com/en-us/dotnet/api/System.ICloneable 'System.ICloneable')  

| Constructors | |
| :--- | :--- |
| [Permutation(Permutation)](Permutation__ctor_E00HfamGV9ylQfWVG97CMg.md 'BoSSS.Foundation.Comm.Permutation.Permutation(BoSSS.Foundation.Comm.Permutation)') | constructor used by [Invert()](Permutation_Invert().md 'BoSSS.Foundation.Comm.Permutation.Invert()'), creates a NON-shallow copy;<br/> |
| [Permutation(int, MPI_Comm)](Permutation__ctor_IhKHBwzdkJRyyBxoWiMqxg.md 'BoSSS.Foundation.Comm.Permutation.Permutation(int, MPI.Wrappers.MPI_Comm)') | creates an empty Permutation (filled with invalid, negative entries)<br/> |
| [Permutation(long[], MPI_Comm)](Permutation__ctor_NmbeaM2tdGTftEYTyDNJ9g.md 'BoSSS.Foundation.Comm.Permutation.Permutation(long[], MPI.Wrappers.MPI_Comm)') | creates a permutation with user-defined entries;<br/>The "correctness" (each entry occurs exactly once over all processes,<br/>and the lowest entry is 0 an no number is skipped) is NOT tested;<br/> |

| Fields | |
| :--- | :--- |
| [m_Comm](Permutation_m_Comm.md 'BoSSS.Foundation.Comm.Permutation.m_Comm') | MPI communicator on which this permutation 'lives' on<br/> |
| [m_Partition](Permutation_m_Partition.md 'BoSSS.Foundation.Comm.Permutation.m_Partition') | [Partitioning](Permutation_Partitioning.md 'BoSSS.Foundation.Comm.Permutation.Partitioning') |
| [m_Values](Permutation_m_Values.md 'BoSSS.Foundation.Comm.Permutation.m_Values') | [Values](Permutation_Values.md 'BoSSS.Foundation.Comm.Permutation.Values') |

| Properties | |
| :--- | :--- |
| [i0Offset](Permutation_i0Offset.md 'BoSSS.Foundation.Comm.Permutation.i0Offset') | index offset for the first entry of the permutation stored by<br/>this process<br/> |
| [LocalLength](Permutation_LocalLength.md 'BoSSS.Foundation.Comm.Permutation.LocalLength') | returns the number of permutation entries which are stored by<br/>this processor;<br/> |
| [Partitioning](Permutation_Partitioning.md 'BoSSS.Foundation.Comm.Permutation.Partitioning') | partition over MPI processes for this permutation<br/> |
| [TotalLength](Permutation_TotalLength.md 'BoSSS.Foundation.Comm.Permutation.TotalLength') | total length of the permutation over all processes<br/> |
| [Values](Permutation_Values.md 'BoSSS.Foundation.Comm.Permutation.Values') | permutation values in the actual process; user must ensure that<br/>this values represent a valid permutation among all processes,<br/>otherwise the behavior of the operations is undefined;<br/> |

| Methods | |
| :--- | :--- |
| [ApplyToVector&lt;I&gt;(IList&lt;I&gt;, IList&lt;I&gt;, IPartitioning)](Permutation_ApplyToVector_aIPvFALN9lPOGUJuMdMyJQ.md 'BoSSS.Foundation.Comm.Permutation.ApplyToVector&lt;I&gt;(System.Collections.Generic.IList&lt;I&gt;, System.Collections.Generic.IList&lt;I&gt;, ilPSP.IPartitioning)') | Resorts a vector according to this permutation, i.e. the<br/>-th item of the input vector is copied to the<br/>[Values](Permutation_Values.md 'BoSSS.Foundation.Comm.Permutation.Values')[j]-th entry of the output vector.<br/> |
| [ApplyToVector&lt;I&gt;(IList&lt;I&gt;, IList&lt;I&gt;)](Permutation_ApplyToVector_BguHDT2ei8AvcXf320ngCQ.md 'BoSSS.Foundation.Comm.Permutation.ApplyToVector&lt;I&gt;(System.Collections.Generic.IList&lt;I&gt;, System.Collections.Generic.IList&lt;I&gt;)') | Resorts a vector according to this permutation, i.e. the<br/>-th item of the input vector is copied to the<br/>[Values](Permutation_Values.md 'BoSSS.Foundation.Comm.Permutation.Values')[j]-th entry of the output vector.<br/> |
| [Clone()](Permutation_Clone().md 'BoSSS.Foundation.Comm.Permutation.Clone()') | Cloning.<br/> |
| [Equals(object)](Permutation_Equals_L5RXAMbT3nmwU3Uf+wW0lg.md 'BoSSS.Foundation.Comm.Permutation.Equals(object)') | equality of permutations;<br/> |
| [EvaluatePermutation&lt;T1,T2&gt;(T1, T2)](Permutation_EvaluatePermutation_eGT9x+Is9D7e6OvUtb2tXw.md 'BoSSS.Foundation.Comm.Permutation.EvaluatePermutation&lt;T1,T2&gt;(T1, T2)') | parallel evaluator; For arguments which are not stored on this process,<br/>other processes are asked.<br/> |
| [GetHashCode()](Permutation_GetHashCode().md 'BoSSS.Foundation.Comm.Permutation.GetHashCode()') | some hash code<br/> |
| [Invert()](Permutation_Invert().md 'BoSSS.Foundation.Comm.Permutation.Invert()') | performs a parallel inversion of this permutation<br/> |

| Operators | |
| :--- | :--- |
| [operator *(Permutation, Permutation)](Permutation_op_Multiply_IXXPzNoZPwTtU8B5nCYG0Q.md 'BoSSS.Foundation.Comm.Permutation.op_Multiply(BoSSS.Foundation.Comm.Permutation, BoSSS.Foundation.Comm.Permutation)') | Permutation composition.<br/> |
