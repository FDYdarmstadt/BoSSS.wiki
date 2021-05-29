#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements')
## Point Class
The point reference element, i.e. \f$ K^{\textrm{point}} = \{ 0 \} \f$.  
```csharp
public class Point : BoSSS.Foundation.Grid.RefElements.RefElement
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement') &#129106; Point  

| Constructors | |
| :--- | :--- |
| [Point()](Point_Point().md 'BoSSS.Foundation.Grid.RefElements.Point.Point()') | default constructor<br/> |

| Properties | |
| :--- | :--- |
| [HighestKnownOrder](Point_HighestKnownOrder.md 'BoSSS.Foundation.Grid.RefElements.Point.HighestKnownOrder') | the maximum positive integer<br/> |
| [Instance](Point_Instance.md 'BoSSS.Foundation.Grid.RefElements.Point.Instance') | Access to the single, global instance.<br/> |
| [SpatialDimension](Point_SpatialDimension.md 'BoSSS.Foundation.Grid.RefElements.Point.SpatialDimension') | dimension of a point is 0;<br/> |

| Methods | |
| :--- | :--- |
| [GetBruteForceQuadRule(int, int)](Point_GetBruteForceQuadRule_1Xepdia_EpD6YPeOrzSGSw.md 'BoSSS.Foundation.Grid.RefElements.Point.GetBruteForceQuadRule(int, int)') | here, the same issues as for [GetQuadratureRule(int)](Point_GetQuadratureRule_PF+KyWyDD_owl9gw6MPecQ.md 'BoSSS.Foundation.Grid.RefElements.Point.GetQuadratureRule(int)') apply;<br/> |
| [GetForeignElementType(CellType, ExchangeFormats, string, int)](Point_GetForeignElementType_aBMrxztBXok9dWkKmnTdGw.md 'BoSSS.Foundation.Grid.RefElements.Point.GetForeignElementType(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.Grid.RefElements.RefElement.ExchangeFormats, string, int)') | [GetForeignElementType(CellType, ExchangeFormats, string, int)](RefElement_GetForeignElementType_VpaiDVGHnVGJgWiO4eWBBg.md 'BoSSS.Foundation.Grid.RefElements.RefElement.GetForeignElementType(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.Grid.RefElements.RefElement.ExchangeFormats, string, int)') |
| [GetInterpolationNodes_NonLin(CellType, NodeSet, PolynomialList, int[], int[])](Point_GetInterpolationNodes_NonLin_GUlTr5g+zEgJ4pABHczCTg.md 'BoSSS.Foundation.Grid.RefElements.Point.GetInterpolationNodes_NonLin(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.NodeSet, BoSSS.Foundation.Grid.PolynomialList, int[], int[])') | Not implemented.<br/> |
| [GetNodeSet(int, MultidimensionalArray, int[])](Point_GetNodeSet_SjA5hV4UEfHoFNq5yx0MMQ.md 'BoSSS.Foundation.Grid.RefElements.Point.GetNodeSet(int, ilPSP.MultidimensionalArray, int[])') | Operation not meaningful for zero-dimensional object.<br/> |
| [GetQuadratureRule(int)](Point_GetQuadratureRule_PF+KyWyDD_owl9gw6MPecQ.md 'BoSSS.Foundation.Grid.RefElements.Point.GetQuadratureRule(int)') | quadrature for a point is trivial - it's just evaluation a the point,<br/>so there is only one quadrature rule with one node that is valid for any order;<br/> |
| [GetSubdivision()](Point_GetSubdivision().md 'BoSSS.Foundation.Grid.RefElements.Point.GetSubdivision()') | the Point cannot be subdivided - the subdivision contains only one element;<br/> |
| [IsWithin(double[], double)](Point_IsWithin_dKKuO9qwKfd3WtgY5zqHKg.md 'BoSSS.Foundation.Grid.RefElements.Point.IsWithin(double[], double)') | tests whether [pt](Point_IsWithin_dKKuO9qwKfd3WtgY5zqHKg.md#BoSSS_Foundation_Grid_RefElements_Point_IsWithin(double___double)_pt 'BoSSS.Foundation.Grid.RefElements.Point.IsWithin(double[], double).pt') is within the convex hull of<br/>vertices or not;<br/> |
| [TransformFaceCoordinates(int, MultidimensionalArray, MultidimensionalArray)](Point_TransformFaceCoordinates_CHo+6y8vlJIhLI_bexoLKg.md 'BoSSS.Foundation.Grid.RefElements.Point.TransformFaceCoordinates(int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray)') | not supported - a point has no edges;<br/> |
