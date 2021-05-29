#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid')
## PolynomialList Class
A list of polynomials. The purpose of this class is to optimize the   
evaluation of polynomials and their derivatives. Since this is usually done  
for multiple polynomials at once, optimizations can be made.  
```csharp
public class PolynomialList :
System.Collections.Generic.IList<BoSSS.Foundation.Grid.Polynomial>,
System.Collections.Generic.ICollection<BoSSS.Foundation.Grid.Polynomial>,
System.Collections.Generic.IEnumerable<BoSSS.Foundation.Grid.Polynomial>,
System.Collections.IEnumerable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; PolynomialList  

Implements [System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[Polynomial](Polynomial.md 'BoSSS.Foundation.Grid.Polynomial')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1'), [System.Collections.Generic.ICollection&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.ICollection-1 'System.Collections.Generic.ICollection`1')[Polynomial](Polynomial.md 'BoSSS.Foundation.Grid.Polynomial')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.ICollection-1 'System.Collections.Generic.ICollection`1'), [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Polynomial](Polynomial.md 'BoSSS.Foundation.Grid.Polynomial')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1'), [System.Collections.IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.IEnumerable 'System.Collections.IEnumerable')  

| Constructors | |
| :--- | :--- |
| [PolynomialList(IEnumerable&lt;Polynomial&gt;)](PolynomialList__ctor_rSbym7ii7RqgDcPCA73qFA.md 'BoSSS.Foundation.Grid.PolynomialList.PolynomialList(System.Collections.Generic.IEnumerable&lt;BoSSS.Foundation.Grid.Polynomial&gt;)') | ctor.<br/> |

| Properties | |
| :--- | :--- |
| [Count](PolynomialList_Count.md 'BoSSS.Foundation.Grid.PolynomialList.Count') | Number of polynomials in the list.<br/> |
| [IsReadOnly](PolynomialList_IsReadOnly.md 'BoSSS.Foundation.Grid.PolynomialList.IsReadOnly') | yes.<br/> |
| [MaxAbsoluteDegree](PolynomialList_MaxAbsoluteDegree.md 'BoSSS.Foundation.Grid.PolynomialList.MaxAbsoluteDegree') | The maximum [AbsoluteDegree](Polynomial_AbsoluteDegree.md 'BoSSS.Foundation.Grid.Polynomial.AbsoluteDegree') over all polynomials.<br/> |
| [SpatialDimension](PolynomialList_SpatialDimension.md 'BoSSS.Foundation.Grid.PolynomialList.SpatialDimension') | Spatial dimension in which all polynomials are defined.<br/> |
| [this[int]](PolynomialList_Item_KYoR2xSzFREUVqgR8D+GPA.md 'BoSSS.Foundation.Grid.PolynomialList.this[int]') | Returns the [index](PolynomialList_Item_KYoR2xSzFREUVqgR8D+GPA.md#BoSSS_Foundation_Grid_PolynomialList_this_int__index 'BoSSS.Foundation.Grid.PolynomialList.this[int].index')-th polynomial.<br/>Setting is not supported, since this list is read-only.<br/> |
| [Values](PolynomialList_Values.md 'BoSSS.Foundation.Grid.PolynomialList.Values') | Cached evaluation.<br/> |

| Methods | |
| :--- | :--- |
| [Add(Polynomial)](PolynomialList_Add_PP0vS9VCODjyo67NJ2aoKA.md 'BoSSS.Foundation.Grid.PolynomialList.Add(BoSSS.Foundation.Grid.Polynomial)') | Not supported - this is read-only.<br/> |
| [Clear()](PolynomialList_Clear().md 'BoSSS.Foundation.Grid.PolynomialList.Clear()') | Not supported - this is read-only.<br/> |
| [Contains(Polynomial)](PolynomialList_Contains_zDeys2RkKm21gHIEtjnYFA.md 'BoSSS.Foundation.Grid.PolynomialList.Contains(BoSSS.Foundation.Grid.Polynomial)') | As defined by interface [System.Collections.Generic.IList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1').<br/> |
| [CopyTo(Polynomial[], int)](PolynomialList_CopyTo_wI1JXllks1KbkeAMIsKBtw.md 'BoSSS.Foundation.Grid.PolynomialList.CopyTo(BoSSS.Foundation.Grid.Polynomial[], int)') | As defined by interface [System.Collections.Generic.IList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1').<br/> |
| [Evaluate(NodeSet, MultidimensionalArray)](PolynomialList_Evaluate_YI8iOSV8m8kD3uGMyYqe9g.md 'BoSSS.Foundation.Grid.PolynomialList.Evaluate(BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray)') | Non-cached evaluation.<br/> |
| [FirstPolynomialIndexforDegree(int)](PolynomialList_FirstPolynomialIndexforDegree_I32L8vp5iX1sPAY09UuopQ.md 'BoSSS.Foundation.Grid.PolynomialList.FirstPolynomialIndexforDegree(int)') | returns the index of the first polynomial (see [Polynomials](https://docs.microsoft.com/en-us/dotnet/api/Polynomials 'Polynomials'))<br/>which is of degree [deg](PolynomialList_FirstPolynomialIndexforDegree_I32L8vp5iX1sPAY09UuopQ.md#BoSSS_Foundation_Grid_PolynomialList_FirstPolynomialIndexforDegree(int)_deg 'BoSSS.Foundation.Grid.PolynomialList.FirstPolynomialIndexforDegree(int).deg');<br/>(see also [NoOfPolynomialsPerDegree(int)](PolynomialList_NoOfPolynomialsPerDegree_F5SMCwPY06Ghy9XaYBTvhw.md 'BoSSS.Foundation.Grid.PolynomialList.NoOfPolynomialsPerDegree(int)'));<br/> |
| [GetEnumerator()](PolynomialList_GetEnumerator().md 'BoSSS.Foundation.Grid.PolynomialList.GetEnumerator()') | As defined by interface [System.Collections.Generic.IList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1').<br/> |
| [IndexOf(Polynomial)](PolynomialList_IndexOf_6KRFRvFGEMpDAmaPKAgM2A.md 'BoSSS.Foundation.Grid.PolynomialList.IndexOf(BoSSS.Foundation.Grid.Polynomial)') | As defined by interface [System.Collections.Generic.IList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1').<br/> |
| [Insert(int, Polynomial)](PolynomialList_Insert_yuDe1ZaZwetcNqo5M0ZLfQ.md 'BoSSS.Foundation.Grid.PolynomialList.Insert(int, BoSSS.Foundation.Grid.Polynomial)') | Not supported - this is read-only.<br/> |
| [NoOfPolynomialsPerDegree(int)](PolynomialList_NoOfPolynomialsPerDegree_F5SMCwPY06Ghy9XaYBTvhw.md 'BoSSS.Foundation.Grid.PolynomialList.NoOfPolynomialsPerDegree(int)') | returns the number of basis polynomials<br/>which are of degree [deg](PolynomialList_NoOfPolynomialsPerDegree_F5SMCwPY06Ghy9XaYBTvhw.md#BoSSS_Foundation_Grid_PolynomialList_NoOfPolynomialsPerDegree(int)_deg 'BoSSS.Foundation.Grid.PolynomialList.NoOfPolynomialsPerDegree(int).deg');<br/>(see also [FirstPolynomialIndexforDegree(int)](PolynomialList_FirstPolynomialIndexforDegree_I32L8vp5iX1sPAY09UuopQ.md 'BoSSS.Foundation.Grid.PolynomialList.FirstPolynomialIndexforDegree(int)'));<br/> |
| [Remove(Polynomial)](PolynomialList_Remove_YEC64VevRkZB14wgQzjFPg.md 'BoSSS.Foundation.Grid.PolynomialList.Remove(BoSSS.Foundation.Grid.Polynomial)') | Not supported - this is read-only.<br/> |
| [RemoveAt(int)](PolynomialList_RemoveAt_dBPWKX_Fc1D0zYvFTF_QUw.md 'BoSSS.Foundation.Grid.PolynomialList.RemoveAt(int)') | Not supported - this is read-only.<br/> |

| Explicit Interface Implementations | |
| :--- | :--- |
| [System.Collections.IEnumerable.GetEnumerator()](PolynomialList_System_Collections_IEnumerable_GetEnumerator().md 'BoSSS.Foundation.Grid.PolynomialList.System.Collections.IEnumerable.GetEnumerator()') | As defined by interface [System.Collections.Generic.IList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1').<br/> |
