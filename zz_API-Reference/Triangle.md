#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements')
## Triangle Class
The triangular reference element \f$ K^{\textrm{tri}}  \f$.  
```csharp
public class Triangle : BoSSS.Foundation.Grid.RefElements.RefElement
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement') &#129106; Triangle  
### Remarks
The vertices in the reference space are:  
    \f[  
    \left[  
      (0,                      \frac{4}{3}),  
      (-\frac{2}{3} \sqrt{3}, -\frac{2}{3}),  
      ( \frac{2}{3} \sqrt{3}, -\frac{2}{3})   
    \right]  
    \f]  

| Constructors | |
| :--- | :--- |
| [Triangle()](Triangle_Triangle().md 'BoSSS.Foundation.Grid.RefElements.Triangle.Triangle()') | constructs a new triangle simplex<br/> |

| Properties | |
| :--- | :--- |
| [Instance](Triangle_Instance.md 'BoSSS.Foundation.Grid.RefElements.Triangle.Instance') | Access to the single, global instance.<br/> |

| Methods | |
| :--- | :--- |
| [GetForeignElementType(CellType, ExchangeFormats, string, int)](Triangle_GetForeignElementType_5XZbV6ufWE1FUwufCkOdmQ.md 'BoSSS.Foundation.Grid.RefElements.Triangle.GetForeignElementType(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.Grid.RefElements.RefElement.ExchangeFormats, string, int)') | [GetForeignElementType(CellType, ExchangeFormats, string, int)](RefElement_GetForeignElementType_VpaiDVGHnVGJgWiO4eWBBg.md 'BoSSS.Foundation.Grid.RefElements.RefElement.GetForeignElementType(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.Grid.RefElements.RefElement.ExchangeFormats, string, int)') |
| [GetInterpolationNodes_NonLin(CellType, NodeSet, PolynomialList, int[], int[])](Triangle_GetInterpolationNodes_NonLin_xXjRe5eRUT+3TPoGfUA_pw.md 'BoSSS.Foundation.Grid.RefElements.Triangle.GetInterpolationNodes_NonLin(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.NodeSet, BoSSS.Foundation.Grid.PolynomialList, int[], int[])') | [GetInterpolationNodes_NonLin(CellType, NodeSet, PolynomialList, int[], int[])](RefElement_GetInterpolationNodes_NonLin_pP0ppdhuQjotr_i77UUguQ.md 'BoSSS.Foundation.Grid.RefElements.RefElement.GetInterpolationNodes_NonLin(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.NodeSet, BoSSS.Foundation.Grid.PolynomialList, int[], int[])') |
| [GetNodeSet(int, MultidimensionalArray, int[])](Triangle_GetNodeSet_yIajWu5RJNe431UtLUvxxw.md 'BoSSS.Foundation.Grid.RefElements.Triangle.GetNodeSet(int, ilPSP.MultidimensionalArray, int[])') | see [GetNodeSet(int, MultidimensionalArray, int[])](RefElement_GetNodeSet_6vdkgtlyW6_AQ+s1AepIsQ.md 'BoSSS.Foundation.Grid.RefElements.RefElement.GetNodeSet(int, ilPSP.MultidimensionalArray, int[])') |
| [GetSubdivision()](Triangle_GetSubdivision().md 'BoSSS.Foundation.Grid.RefElements.Triangle.GetSubdivision()') | partitions this triangle into 4 subtringles of equal size;<br/> |
| [IsWithin(double[], double)](Triangle_IsWithin_nuEDZ5yUJC_jdr0XPSvZpA.md 'BoSSS.Foundation.Grid.RefElements.Triangle.IsWithin(double[], double)') | tests whether [pt](Triangle_IsWithin_nuEDZ5yUJC_jdr0XPSvZpA.md#BoSSS_Foundation_Grid_RefElements_Triangle_IsWithin(double___double)_pt 'BoSSS.Foundation.Grid.RefElements.Triangle.IsWithin(double[], double).pt') is within the convex hull of<br/>vertices or not;<br/> |
| [TransformFaceCoordinates(int, MultidimensionalArray, MultidimensionalArray)](Triangle_TransformFaceCoordinates_J9rj6zLQ6SFvvjfSue4JFA.md 'BoSSS.Foundation.Grid.RefElements.Triangle.TransformFaceCoordinates(int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray)') | transforms some vertices from local edge coordinates to the local coorinate system of this<br/>simplex<br/> |
