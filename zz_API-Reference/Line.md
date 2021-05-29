#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements')
## Line Class
The line reference element, i.e. \f$ K^{\textrm{line}} = ( -1,1 ) \f$.  
```csharp
public class Line : BoSSS.Foundation.Grid.RefElements.RefElement
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement') &#129106; Line  

| Constructors | |
| :--- | :--- |
| [Line()](Line_Line().md 'BoSSS.Foundation.Grid.RefElements.Line.Line()') | default constructor<br/> |

| Properties | |
| :--- | :--- |
| [FaceTrafoGramianSqrt](Line_FaceTrafoGramianSqrt.md 'BoSSS.Foundation.Grid.RefElements.Line.FaceTrafoGramianSqrt') | Always 1.0 for the line-element.<br/> |
| [Instance](Line_Instance.md 'BoSSS.Foundation.Grid.RefElements.Line.Instance') | Access to the single, global instance.<br/> |

| Methods | |
| :--- | :--- |
| [GetForeignElementType(CellType, ExchangeFormats, string, int)](Line_GetForeignElementType_4NJ3egBERUs2n6+VBXw9uw.md 'BoSSS.Foundation.Grid.RefElements.Line.GetForeignElementType(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.Grid.RefElements.RefElement.ExchangeFormats, string, int)') | [GetForeignElementType(CellType, ExchangeFormats, string, int)](RefElement_GetForeignElementType_VpaiDVGHnVGJgWiO4eWBBg.md 'BoSSS.Foundation.Grid.RefElements.RefElement.GetForeignElementType(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.Grid.RefElements.RefElement.ExchangeFormats, string, int)') |
| [GetInterpolationNodes_NonLin(CellType, NodeSet, PolynomialList, int[], int[])](Line_GetInterpolationNodes_NonLin_FgCKJLSrueSO3Ed2lDWp0Q.md 'BoSSS.Foundation.Grid.RefElements.Line.GetInterpolationNodes_NonLin(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.NodeSet, BoSSS.Foundation.Grid.PolynomialList, int[], int[])') | [GetInterpolationNodes_NonLin(CellType, NodeSet, PolynomialList, int[], int[])](RefElement_GetInterpolationNodes_NonLin_pP0ppdhuQjotr_i77UUguQ.md 'BoSSS.Foundation.Grid.RefElements.RefElement.GetInterpolationNodes_NonLin(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.NodeSet, BoSSS.Foundation.Grid.PolynomialList, int[], int[])') |
| [GetNodeSet(int, MultidimensionalArray, int[])](Line_GetNodeSet_k97Eg_Ft+H4VlSdYGibE7w.md 'BoSSS.Foundation.Grid.RefElements.Line.GetNodeSet(int, ilPSP.MultidimensionalArray, int[])') | see [GetNodeSet(int, MultidimensionalArray, int[])](RefElement_GetNodeSet_6vdkgtlyW6_AQ+s1AepIsQ.md 'BoSSS.Foundation.Grid.RefElements.RefElement.GetNodeSet(int, ilPSP.MultidimensionalArray, int[])') |
| [GetSubdivision()](Line_GetSubdivision().md 'BoSSS.Foundation.Grid.RefElements.Line.GetSubdivision()') | splits the line element int two sub-lines<br/> |
| [IsWithin(double[], double)](Line_IsWithin_kUU19AZaYRn9Y7ZthqqaXg.md 'BoSSS.Foundation.Grid.RefElements.Line.IsWithin(double[], double)') | Tests whether [pt](Line_IsWithin_kUU19AZaYRn9Y7ZthqqaXg.md#BoSSS_Foundation_Grid_RefElements_Line_IsWithin(double___double)_pt 'BoSSS.Foundation.Grid.RefElements.Line.IsWithin(double[], double).pt') is within the convex hull of<br/>vertices or not;<br/> |
| [TransformFaceCoordinates(int, MultidimensionalArray, MultidimensionalArray)](Line_TransformFaceCoordinates_Q2f0IoFlmkN0mv0kaw+Zkw.md 'BoSSS.Foundation.Grid.RefElements.Line.TransformFaceCoordinates(int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray)') | transforms some vertices from local edge coordinates to the local coorinate system of this<br/>simplex<br/> |
