#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## CoordinateVector Class
By using a [CoordinateMapping](CoordinateMapping.md 'BoSSS.Foundation.CoordinateMapping'), this class  
presents the DG coordinates of a list of [DGField](DGField.md 'BoSSS.Foundation.DGField')-objects  
as one one-dimensional vector, without allocating additional memory.  
```csharp
public class CoordinateVector :
System.Collections.Generic.IList<double>,
System.Collections.Generic.ICollection<double>,
System.Collections.Generic.IEnumerable<double>,
System.Collections.IEnumerable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; CoordinateVector  

Implements [System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1'), [System.Collections.Generic.ICollection&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.ICollection-1 'System.Collections.Generic.ICollection`1')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.ICollection-1 'System.Collections.Generic.ICollection`1'), [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1'), [System.Collections.IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.IEnumerable 'System.Collections.IEnumerable')  

| Constructors | |
| :--- | :--- |
| [CoordinateVector(bool, DGField[])](CoordinateVector__ctor_OgmSIpB94tvEFtQS0zuwTA.md 'BoSSS.Foundation.CoordinateVector.CoordinateVector(bool, BoSSS.Foundation.DGField[])') | Constructs a new vector, based on the list of DG fields,<br/>[fields](CoordinateVector__ctor_OgmSIpB94tvEFtQS0zuwTA.md#BoSSS_Foundation_CoordinateVector_CoordinateVector(bool_BoSSS_Foundation_DGField__)_fields 'BoSSS.Foundation.CoordinateVector.CoordinateVector(bool, BoSSS.Foundation.DGField[]).fields');<br/> |
| [CoordinateVector(CoordinateMapping, bool)](CoordinateVector__ctor_hcQT4WUDRnh8CIF+Rca6BQ.md 'BoSSS.Foundation.CoordinateVector.CoordinateVector(BoSSS.Foundation.CoordinateMapping, bool)') | Constructs a new vector, based on the mapping [mapping](CoordinateVector__ctor_hcQT4WUDRnh8CIF+Rca6BQ.md#BoSSS_Foundation_CoordinateVector_CoordinateVector(BoSSS_Foundation_CoordinateMapping_bool)_mapping 'BoSSS.Foundation.CoordinateVector.CoordinateVector(BoSSS.Foundation.CoordinateMapping, bool).mapping');<br/> |
| [CoordinateVector(CoordinateMapping)](CoordinateVector__ctor_6xc5VOsfOUumatlp3LYR5w.md 'BoSSS.Foundation.CoordinateVector.CoordinateVector(BoSSS.Foundation.CoordinateMapping)') | Constructs a new vector, based on the mapping [mapping](CoordinateVector__ctor_6xc5VOsfOUumatlp3LYR5w.md#BoSSS_Foundation_CoordinateVector_CoordinateVector(BoSSS_Foundation_CoordinateMapping)_mapping 'BoSSS.Foundation.CoordinateVector.CoordinateVector(BoSSS.Foundation.CoordinateMapping).mapping');<br/> |
| [CoordinateVector(DGField[])](CoordinateVector__ctor_WvxZY_r8FGBv5epGEWMsig.md 'BoSSS.Foundation.CoordinateVector.CoordinateVector(BoSSS.Foundation.DGField[])') | Constructs a new vector, based on the list of DG fields,<br/>[fields](CoordinateVector__ctor_WvxZY_r8FGBv5epGEWMsig.md#BoSSS_Foundation_CoordinateVector_CoordinateVector(BoSSS_Foundation_DGField__)_fields 'BoSSS.Foundation.CoordinateVector.CoordinateVector(BoSSS.Foundation.DGField[]).fields');<br/> |
| [CoordinateVector(IEnumerable&lt;DGField&gt;)](CoordinateVector__ctor_ZbwUtMk7PsRZDOCkxe+Gqg.md 'BoSSS.Foundation.CoordinateVector.CoordinateVector(System.Collections.Generic.IEnumerable&lt;BoSSS.Foundation.DGField&gt;)') | Constructs a new vector, based on the list of DG fields,<br/>[fields](CoordinateVector__ctor_ZbwUtMk7PsRZDOCkxe+Gqg.md#BoSSS_Foundation_CoordinateVector_CoordinateVector(System_Collections_Generic_IEnumerable_BoSSS_Foundation_DGField_)_fields 'BoSSS.Foundation.CoordinateVector.CoordinateVector(System.Collections.Generic.IEnumerable&lt;BoSSS.Foundation.DGField&gt;).fields');<br/> |

| Fields | |
| :--- | :--- |
| [m_mapping](CoordinateVector_m_mapping.md 'BoSSS.Foundation.CoordinateVector.m_mapping') | [Mapping](CoordinateVector_Mapping.md 'BoSSS.Foundation.CoordinateVector.Mapping') |

| Properties | |
| :--- | :--- |
| [Count](CoordinateVector_Count.md 'BoSSS.Foundation.CoordinateVector.Count') | length of this vector, see [PresentExternal](CoordinateVector_PresentExternal.md 'BoSSS.Foundation.CoordinateVector.PresentExternal') |
| [Fields](CoordinateVector_Fields.md 'BoSSS.Foundation.CoordinateVector.Fields') | DG fields that are presented by this vector <br/> |
| [IsReadOnly](CoordinateVector_IsReadOnly.md 'BoSSS.Foundation.CoordinateVector.IsReadOnly') | false<br/> |
| [Length](CoordinateVector_Length.md 'BoSSS.Foundation.CoordinateVector.Length') | Alias for this.Count<br/>length of this vector, see [PresentExternal](CoordinateVector_PresentExternal.md 'BoSSS.Foundation.CoordinateVector.PresentExternal') |
| [Mapping](CoordinateVector_Mapping.md 'BoSSS.Foundation.CoordinateVector.Mapping') | the mapping of this vector to the list of DG fields;<br/> |
| [PresentExternal](CoordinateVector_PresentExternal.md 'BoSSS.Foundation.CoordinateVector.PresentExternal') | if true, also the DG coordinates of external cells (aka. ghost cells) are<br/>presented in this vector;<br/>This property can only be set at construction time.<br/> |
| [this[int]](CoordinateVector_Item_dgTl4vXlvHhHexNMlVxMMQ.md 'BoSSS.Foundation.CoordinateVector.this[int]') | access all coordinates of all [DGField](DGField.md 'BoSSS.Foundation.DGField')'s as a linear array<br/> |

| Methods | |
| :--- | :--- |
| [Acc&lt;T&gt;(double, T)](CoordinateVector_Acc_14Sl4EB0F_uDX6dmZVt+cA.md 'BoSSS.Foundation.CoordinateVector.Acc&lt;T&gt;(double, T)') | accumulates a vector to the coordinates of all fields in this mapping (see [Fields](CoordinateMapping_Fields.md 'BoSSS.Foundation.CoordinateMapping.Fields'));<br/> |
| [Add(double)](CoordinateVector_Add_aNpYK180PWdCcwuJjlHozQ.md 'BoSSS.Foundation.CoordinateVector.Add(double)') | not supported - array is static (i.e length cannot be changed);<br/> |
| [axpy&lt;VectorType&gt;(VectorType, double)](CoordinateVector_axpy_r6Uzdjhfap6z7WAizctUrw.md 'BoSSS.Foundation.CoordinateVector.axpy&lt;VectorType&gt;(VectorType, double)') | this = this + [x](CoordinateVector_axpy_r6Uzdjhfap6z7WAizctUrw.md#BoSSS_Foundation_CoordinateVector_axpy_VectorType_(VectorType_double)_x 'BoSSS.Foundation.CoordinateVector.axpy&lt;VectorType&gt;(VectorType, double).x')*[xScale](CoordinateVector_axpy_r6Uzdjhfap6z7WAizctUrw.md#BoSSS_Foundation_CoordinateVector_axpy_VectorType_(VectorType_double)_xScale 'BoSSS.Foundation.CoordinateVector.axpy&lt;VectorType&gt;(VectorType, double).xScale');<br/>using this function changes the coordinates of the fields in this mapping ([Fields](CoordinateMapping_Fields.md 'BoSSS.Foundation.CoordinateMapping.Fields'));<br/>Also external cells are affected;<br/> |
| [Clear()](CoordinateVector_Clear().md 'BoSSS.Foundation.CoordinateVector.Clear()') | sets all entries to 0.0;<br/> |
| [Contains(double)](CoordinateVector_Contains_PBxnrNUX8ryHPf4idMZ8BA.md 'BoSSS.Foundation.CoordinateVector.Contains(double)') | not supported;<br/> |
| [Copy&lt;T&gt;(T, int, bool)](CoordinateVector_Copy_n35lcn8YRPV4keBf1Ew_Gw.md 'BoSSS.Foundation.CoordinateVector.Copy&lt;T&gt;(T, int, bool)') | implementation of the [CopyTo(double[], int)](CoordinateVector_CopyTo_pltPI0QwFSjClZbFZdQiHg.md 'BoSSS.Foundation.CoordinateVector.CopyTo(double[], int)') and [CopyFrom&lt;T&gt;(T, int)](CoordinateVector_CopyFrom_eRn2agvjucsEt5GztbYtKg.md 'BoSSS.Foundation.CoordinateVector.CopyFrom&lt;T&gt;(T, int)')<br/>function<br/> |
| [CopyFrom&lt;T&gt;(T, int)](CoordinateVector_CopyFrom_eRn2agvjucsEt5GztbYtKg.md 'BoSSS.Foundation.CoordinateVector.CopyFrom&lt;T&gt;(T, int)') | Copies the content of the vector [array](CoordinateVector_CopyFrom_eRn2agvjucsEt5GztbYtKg.md#BoSSS_Foundation_CoordinateVector_CopyFrom_T_(T_int)_array 'BoSSS.Foundation.CoordinateVector.CopyFrom&lt;T&gt;(T, int).array') into the <br/>[DGField](DGField.md 'BoSSS.Foundation.DGField')'s in this mapping ([Fields](CoordinateMapping_Fields.md 'BoSSS.Foundation.CoordinateMapping.Fields'));<br/>External cells are also copied, but no network update occurs.<br/> |
| [CopyTo(double[], int)](CoordinateVector_CopyTo_pltPI0QwFSjClZbFZdQiHg.md 'BoSSS.Foundation.CoordinateVector.CopyTo(double[], int)') | Copies the content of the [DGField](DGField.md 'BoSSS.Foundation.DGField')'s in this mapping ([Fields](CoordinateMapping_Fields.md 'BoSSS.Foundation.CoordinateMapping.Fields'))<br/>to a continuous region of memory;<br/>External cells are also copied, but no network update occurs.<br/> |
| [CopyTo&lt;T&gt;(T, int)](CoordinateVector_CopyTo_wj93AvGzrRNxMuEEwboTbQ.md 'BoSSS.Foundation.CoordinateVector.CopyTo&lt;T&gt;(T, int)') | Copies the content of the [DGField](DGField.md 'BoSSS.Foundation.DGField')'s in this mapping ([Fields](CoordinateMapping_Fields.md 'BoSSS.Foundation.CoordinateMapping.Fields'))<br/>to a continuous region of memory;<br/>External cells are also copied, but no network update occurs.<br/> |
| [GetEnumerator()](CoordinateVector_GetEnumerator().md 'BoSSS.Foundation.CoordinateVector.GetEnumerator()') | returns an enumerator;<br/> |
| [IndexOf(double)](CoordinateVector_IndexOf_jedcs+XCb0uyL7FUsYUwvQ.md 'BoSSS.Foundation.CoordinateVector.IndexOf(double)') | implemented from interface, but not supported;<br/> |
| [Insert(int, double)](CoordinateVector_Insert_YLpRGkW9Tr8Qc7eqpufCOQ.md 'BoSSS.Foundation.CoordinateVector.Insert(int, double)') | not supported - array is static;<br/> |
| [Remove(double)](CoordinateVector_Remove_GxaQhKymhoFQZwqZBPbKTg.md 'BoSSS.Foundation.CoordinateVector.Remove(double)') | not supported - array is static;<br/> |
| [RemoveAt(int)](CoordinateVector_RemoveAt_EyWpeTZb5+KepxfURwkCEA.md 'BoSSS.Foundation.CoordinateVector.RemoveAt(int)') | not supported - array is static;<br/> |
| [Scale(double)](CoordinateVector_Scale_MnOS+TB+wTS9_6pFcTNRAw.md 'BoSSS.Foundation.CoordinateVector.Scale(double)') | scales all fields in this mapping (see [Fields](CoordinateMapping_Fields.md 'BoSSS.Foundation.CoordinateMapping.Fields')) by a factor [a](CoordinateVector_Scale_MnOS+TB+wTS9_6pFcTNRAw.md#BoSSS_Foundation_CoordinateVector_Scale(double)_a 'BoSSS.Foundation.CoordinateVector.Scale(double).a');<br/> |
| [ToArray()](CoordinateVector_ToArray().md 'BoSSS.Foundation.CoordinateVector.ToArray()') | allocates an array and copies all DG coordiantes into it;<br/> |
