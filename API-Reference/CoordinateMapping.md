#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## CoordinateMapping Class
This class provides bijective mappings:  
<list type="bullet">
  <item>
               First, between <em>local field coordinate indices</em> and <em>local unique indices</em>,
               by the methods <see cref="M:BoSSS.Foundation.CoordinateMapping.LocalUniqueCoordinateIndex(BoSSS.Foundation.DGField,System.Int32,System.Int32)" /> and <see cref="M:BoSSS.Foundation.CoordinateMapping.LocalFieldCoordinateIndex(System.Int32,BoSSS.Foundation.DGField@,System.Int32@,System.Int32@)" />, 
               and ...
              </item>
  <item>
               second, between <em>local unique indices</em> and <em>global unique indices</em>,
               by the methods <see cref="M:BoSSS.Foundation.UnsetteledCoordinateMapping.Global2LocalIndex(System.Int64)" /> and <see cref="M:BoSSS.Foundation.UnsetteledCoordinateMapping.Local2GlobalIndex(System.Int32)" />.
              </item>
</list>  
In easy words, that means it mapps the DG coordinate from a list of fields into one long, one-dimensional vector  
and it converts between indices that are valid only on the actual MPI process (local indices)  
and indices that are valid amoung all MPI processes in the current MPI communicator (global indices).<br />  
In contrast to [UnsetteledCoordinateMapping](UnsetteledCoordinateMapping.md 'BoSSS.Foundation.UnsetteledCoordinateMapping'), this is  
a coordinate mapping that is bound to a specific list of fields  
(instead a list of [Basis](Basis.md 'BoSSS.Foundation.Basis')-objects);  
```csharp
public class CoordinateMapping : BoSSS.Foundation.UnsetteledCoordinateMapping,
System.Collections.Generic.IList<BoSSS.Foundation.DGField>,
System.Collections.Generic.ICollection<BoSSS.Foundation.DGField>,
System.Collections.Generic.IEnumerable<BoSSS.Foundation.DGField>,
System.Collections.IEnumerable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [ilPSP.Partitioning](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.Partitioning 'ilPSP.Partitioning') &#129106; [UnsetteledCoordinateMapping](UnsetteledCoordinateMapping.md 'BoSSS.Foundation.UnsetteledCoordinateMapping') &#129106; CoordinateMapping  

Implements [System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[DGField](DGField.md 'BoSSS.Foundation.DGField')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1'), [System.Collections.Generic.ICollection&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.ICollection-1 'System.Collections.Generic.ICollection`1')[DGField](DGField.md 'BoSSS.Foundation.DGField')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.ICollection-1 'System.Collections.Generic.ICollection`1'), [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[DGField](DGField.md 'BoSSS.Foundation.DGField')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1'), [System.Collections.IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.IEnumerable 'System.Collections.IEnumerable')  
### Remarks
A "<em>local index</em>" is an index that is valid only on the actual MPI process,  
while a "<em>gloabl index</em>" is an index that is valid among all MPI processes   
(in the corresponding MPI communicator).<br />  
A "<em>local field coordinate index</em>" is a tuple (<i>f</i>,<i>j</i>,<i>n</i>), where...<br /><list type="bullet">
  <item>
    <i>f</i> is a <see cref="T:BoSSS.Foundation.DGField" />,</item>
  <item>
    <i>j</i> is a local cell index and </item>
  <item>
    <i>n</i> is a polynomial index;</item>
</list>  
A "<em>local unique index</em>" is a single integer that is unique for every field in this mapping,   
for every local cell and for every polynomial;  

| Constructors | |
| :--- | :--- |
| [CoordinateMapping(DGField[])](CoordinateMapping__ctor_tPZiqHi5v1zbOba+Y9FZvg.md 'BoSSS.Foundation.CoordinateMapping.CoordinateMapping(BoSSS.Foundation.DGField[])') | Constructs a new mapping from an ordered list of fields;<br/> |
| [CoordinateMapping(IGridData)](CoordinateMapping__ctor_uej8Pt4jIbMxaPkUnCXAQQ.md 'BoSSS.Foundation.CoordinateMapping.CoordinateMapping(BoSSS.Foundation.Grid.IGridData)') | Constructs an empty mapping.<br/> |
| [CoordinateMapping(IList&lt;DGField&gt;)](CoordinateMapping__ctor_CYN7Yi7OzFsBMsAiZ27nLA.md 'BoSSS.Foundation.CoordinateMapping.CoordinateMapping(System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;)') | Constructs a new mapping from an ordered list of fields;<br/> |

| Fields | |
| :--- | :--- |
| [m_Fields](CoordinateMapping_m_Fields.md 'BoSSS.Foundation.CoordinateMapping.m_Fields') | the fields in this mapping;<br/> |

| Properties | |
| :--- | :--- |
| [Count](CoordinateMapping_Count.md 'BoSSS.Foundation.CoordinateMapping.Count') | as defined by interface [System.Collections.Generic.IList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1').<br/> |
| [Fields](CoordinateMapping_Fields.md 'BoSSS.Foundation.CoordinateMapping.Fields') | the fields in this mapping; <br/> |
| [IsReadOnly](CoordinateMapping_IsReadOnly.md 'BoSSS.Foundation.CoordinateMapping.IsReadOnly') | true!<br/> |
| [this[int]](CoordinateMapping_Item__7pU2YVjqzrQz0lBEm6OWQ.md 'BoSSS.Foundation.CoordinateMapping.this[int]') | as defined by interface [System.Collections.Generic.IList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1'), setting is not supported<br/> |

| Methods | |
| :--- | :--- |
| [Add(DGField)](CoordinateMapping_Add_NMc20WQ2qKrqePDqf6WvIQ.md 'BoSSS.Foundation.CoordinateMapping.Add(BoSSS.Foundation.DGField)') | as defined by interface [System.Collections.Generic.IList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1'), but not supported<br/> |
| [Clear()](CoordinateMapping_Clear().md 'BoSSS.Foundation.CoordinateMapping.Clear()') | clears all DG fields in the mapping<br/> |
| [Contains(DGField)](CoordinateMapping_Contains_Uhm43HXaLUBoTOmp7pWO8w.md 'BoSSS.Foundation.CoordinateMapping.Contains(BoSSS.Foundation.DGField)') | as defined by interface [System.Collections.Generic.IList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1').<br/> |
| [CopyTo(DGField[], int)](CoordinateMapping_CopyTo_KyouCSXhLQta2IV7ODSw_w.md 'BoSSS.Foundation.CoordinateMapping.CopyTo(BoSSS.Foundation.DGField[], int)') | as defined by interface [System.Collections.Generic.IList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1').<br/> |
| [Equals(object)](CoordinateMapping_Equals_7Y5PLWuwPHVrBIW3JBs7hw.md 'BoSSS.Foundation.CoordinateMapping.Equals(object)') | Two [CoordinateMapping](CoordinateMapping.md 'BoSSS.Foundation.CoordinateMapping') are equal if all entries of their [Fields](CoordinateMapping_Fields.md 'BoSSS.Foundation.CoordinateMapping.Fields')-properties are<br/>equal in reference. Note that this is a very strict condition; if the mappings should be compared just on<br/>[UnsetteledCoordinateMapping](UnsetteledCoordinateMapping.md 'BoSSS.Foundation.UnsetteledCoordinateMapping')-level, the [EqualsUnsetteled(UnsetteledCoordinateMapping)](UnsetteledCoordinateMapping_EqualsUnsetteled_ey5FgICh7RG0fNOCSspUXQ.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.EqualsUnsetteled(BoSSS.Foundation.UnsetteledCoordinateMapping)')-comparison<br/>should be used.<br/> |
| [GetEnumerator()](CoordinateMapping_GetEnumerator().md 'BoSSS.Foundation.CoordinateMapping.GetEnumerator()') | as defined by interface [System.Collections.Generic.IList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1').<br/> |
| [GetHashCode()](CoordinateMapping_GetHashCode().md 'BoSSS.Foundation.CoordinateMapping.GetHashCode()') | calls base implementation<br/> |
| [GlobalUniqueCoordinateIndex(DGField, int, int)](CoordinateMapping_GlobalUniqueCoordinateIndex_5pTZXeLpm7Let6j_J8YrWA.md 'BoSSS.Foundation.CoordinateMapping.GlobalUniqueCoordinateIndex(BoSSS.Foundation.DGField, int, int)') | computes a global unique coordinate index ("global" means over all MPI processors);<br/>this index is unique over all fields (in this mapping), over all cells, over all basis functions;<br/> |
| [IndexOf(DGField)](CoordinateMapping_IndexOf_jTlyKtkII3zVTkdyUXanSw.md 'BoSSS.Foundation.CoordinateMapping.IndexOf(BoSSS.Foundation.DGField)') | as defined by interface [System.Collections.Generic.IList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1').<br/> |
| [Insert(int, DGField)](CoordinateMapping_Insert_U0eeqy66Yj0A9By9CRkVjA.md 'BoSSS.Foundation.CoordinateMapping.Insert(int, BoSSS.Foundation.DGField)') | as defined by interface [System.Collections.Generic.IList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1'), but not supported<br/> |
| [LocalFieldCoordinateIndex(int, DGField, int, int)](CoordinateMapping_LocalFieldCoordinateIndex_1ZRltKbS074LmoEWX88LgA.md 'BoSSS.Foundation.CoordinateMapping.LocalFieldCoordinateIndex(int, BoSSS.Foundation.DGField, int, int)') | inverse mapping of [LocalUniqueCoordinateIndex(DGField, int, int)](CoordinateMapping_LocalUniqueCoordinateIndex_pYWdNEUXQAdYCcsqN1bAKA.md 'BoSSS.Foundation.CoordinateMapping.LocalUniqueCoordinateIndex(BoSSS.Foundation.DGField, int, int)');<br/> |
| [LocalUniqueCoordinateIndex(DGField, int, int)](CoordinateMapping_LocalUniqueCoordinateIndex_pYWdNEUXQAdYCcsqN1bAKA.md 'BoSSS.Foundation.CoordinateMapping.LocalUniqueCoordinateIndex(BoSSS.Foundation.DGField, int, int)') | computes a local unique coordinate index ("local" means local on this processor);<br/>this index is unique over all fields (in this mapping), over all cells, over all basis functions, <br/>but it's only locally (on this processor) valid.<br/>A local index in the update range (smaller than [UnsetteledCoordinateMapping.LocalLength](https://docs.microsoft.com/en-us/dotnet/api/UnsetteledCoordinateMapping.LocalLength 'UnsetteledCoordinateMapping.LocalLength')) can be converted into <br/>a global index by adding [ilPSP.Partitioning.i0](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.Partitioning.i0 'ilPSP.Partitioning.i0').<br/> |
| [Remove(DGField)](CoordinateMapping_Remove_Sy0VLkVy0++nMeO5d4rpAA.md 'BoSSS.Foundation.CoordinateMapping.Remove(BoSSS.Foundation.DGField)') | as defined by interface [System.Collections.Generic.IList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1'), but not supported<br/> |
| [RemoveAt(int)](CoordinateMapping_RemoveAt_++iAYfCifeNmt2_unkfv7g.md 'BoSSS.Foundation.CoordinateMapping.RemoveAt(int)') | as defined by interface [System.Collections.Generic.IList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1'), but not supported<br/> |

| Operators | |
| :--- | :--- |
| [implicit operator DGField[](CoordinateMapping)](CoordinateMapping_op_Implicit_ylv++F0+azjwoehHJ72JKw.md 'BoSSS.Foundation.CoordinateMapping.op_Implicit BoSSS.Foundation.DGField[](BoSSS.Foundation.CoordinateMapping)') | implicit conversion<br/> |

| Explicit Interface Implementations | |
| :--- | :--- |
| [System.Collections.IEnumerable.GetEnumerator()](CoordinateMapping_System_Collections_IEnumerable_GetEnumerator().md 'BoSSS.Foundation.CoordinateMapping.System.Collections.IEnumerable.GetEnumerator()') | as defined by interface [System.Collections.Generic.IList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1').<br/> |
