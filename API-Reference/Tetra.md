#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements')
## Tetra Class
The tetrahedral reference element \f$ K^{\textrm{tetra}}  \f$.  
```csharp
public class Tetra : BoSSS.Foundation.Grid.RefElements.RefElement
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement') &#129106; Tetra  
### Remarks
The vertices of the tetrahedron are:  
    \f[   
    \left[  
       \left( 0, 0, \sqrt{2}  \right),  
       \left( 0, \frac{4}{3}, -\frac{\sqrt{2}}{3}  \right),  
       \left( -\frac{2}{3} \sqrt(3), -\frac{2}{3}, -\frac{\sqrt{2}}{3}  \right),  
       \left(  \frac{2}{3} \sqrt(3), -\frac{2}{3}, -\frac{\sqrt{2}}{3}  \right)  
    \right]  
    \f]  

| Constructors | |
| :--- | :--- |
| [Tetra()](Tetra_Tetra().md 'BoSSS.Foundation.Grid.RefElements.Tetra.Tetra()') | Constructs a new tetrahedron simplex.<br/> |

| Fields | |
| :--- | :--- |
| [vertexMatrix](Tetra_vertexMatrix.md 'BoSSS.Foundation.Grid.RefElements.Tetra.vertexMatrix') | Matrix based on the vertices (see [Vertices](RefElement_Vertices.md 'BoSSS.Foundation.Grid.RefElements.RefElement.Vertices'))<br/>of this object. Required by [IsWithin(double[], double)](Tetra_IsWithin_SN5KXgnQQX814nRK89w3dA.md 'BoSSS.Foundation.Grid.RefElements.Tetra.IsWithin(double[], double)'). Its layout is:<br/>(x1, y1, z1, 1; x2, y2, z2, 1; x3, y3, z3, 1; x4, y4, z4, 1)<br/> |

| Properties | |
| :--- | :--- |
| [Instance](Tetra_Instance.md 'BoSSS.Foundation.Grid.RefElements.Tetra.Instance') | Access to the single, global instance.<br/> |

| Methods | |
| :--- | :--- |
| [GetForeignElementMapping(CellType, ExchangeFormats)](Tetra_GetForeignElementMapping_wMfAU5T7swnxNBQzE4jgoQ.md 'BoSSS.Foundation.Grid.RefElements.Tetra.GetForeignElementMapping(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.Grid.RefElements.RefElement.ExchangeFormats)') | [GetForeignElementMapping(CellType, ExchangeFormats)](RefElement_GetForeignElementMapping_6u1xFwQJzQiQ9rVmcrvSwQ.md 'BoSSS.Foundation.Grid.RefElements.RefElement.GetForeignElementMapping(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.Grid.RefElements.RefElement.ExchangeFormats)') |
| [GetForeignElementType(CellType, ExchangeFormats, string, int)](Tetra_GetForeignElementType_bBxPsFDubNMJ0utd2ZzuKw.md 'BoSSS.Foundation.Grid.RefElements.Tetra.GetForeignElementType(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.Grid.RefElements.RefElement.ExchangeFormats, string, int)') | [GetForeignElementType(CellType, ExchangeFormats, string, int)](RefElement_GetForeignElementType_VpaiDVGHnVGJgWiO4eWBBg.md 'BoSSS.Foundation.Grid.RefElements.RefElement.GetForeignElementType(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.Grid.RefElements.RefElement.ExchangeFormats, string, int)') |
| [GetInterpolationNodes_NonLin(CellType, NodeSet, PolynomialList, int[], int[])](Tetra_GetInterpolationNodes_NonLin_DwcOvWUFht5KGNkLvEH+5w.md 'BoSSS.Foundation.Grid.RefElements.Tetra.GetInterpolationNodes_NonLin(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.NodeSet, BoSSS.Foundation.Grid.PolynomialList, int[], int[])') | [GetInterpolationNodes_NonLin(CellType, NodeSet, PolynomialList, int[], int[])](RefElement_GetInterpolationNodes_NonLin_pP0ppdhuQjotr_i77UUguQ.md 'BoSSS.Foundation.Grid.RefElements.RefElement.GetInterpolationNodes_NonLin(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.NodeSet, BoSSS.Foundation.Grid.PolynomialList, int[], int[])') |
| [GetNodeSet(int, MultidimensionalArray, int[])](Tetra_GetNodeSet_bXV3EUFhpKNSgKbcBhG7LQ.md 'BoSSS.Foundation.Grid.RefElements.Tetra.GetNodeSet(int, ilPSP.MultidimensionalArray, int[])') | see [GetNodeSet(int, MultidimensionalArray, int[])](RefElement_GetNodeSet_6vdkgtlyW6_AQ+s1AepIsQ.md 'BoSSS.Foundation.Grid.RefElements.RefElement.GetNodeSet(int, ilPSP.MultidimensionalArray, int[])') |
| [GetSubdivision()](Tetra_GetSubdivision().md 'BoSSS.Foundation.Grid.RefElements.Tetra.GetSubdivision()') | Evenly partitions this tetrahedron into eight sub-tetrahedrons of equal<br/>size.<br/> |
| [IsWithin(double[], double)](Tetra_IsWithin_SN5KXgnQQX814nRK89w3dA.md 'BoSSS.Foundation.Grid.RefElements.Tetra.IsWithin(double[], double)') | Tests whether [pt](Tetra_IsWithin_SN5KXgnQQX814nRK89w3dA.md#BoSSS_Foundation_Grid_RefElements_Tetra_IsWithin(double___double)_pt 'BoSSS.Foundation.Grid.RefElements.Tetra.IsWithin(double[], double).pt') is within the convex hull of<br/>vertices.<br/> |
| [TransformFaceCoordinates(int, MultidimensionalArray, MultidimensionalArray)](Tetra_TransformFaceCoordinates_azLB_6eqpm0RnFRlPtAeLw.md 'BoSSS.Foundation.Grid.RefElements.Tetra.TransformFaceCoordinates(int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray)') | Transforms the coordinates of the [EdgeVertices](Tetra_TransformFaceCoordinates_azLB_6eqpm0RnFRlPtAeLw.md#BoSSS_Foundation_Grid_RefElements_Tetra_TransformFaceCoordinates(int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_EdgeVertices 'BoSSS.Foundation.Grid.RefElements.Tetra.TransformFaceCoordinates(int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray).EdgeVertices')<br/>(which are given ins local coordinate system of the edge simplex)<br/>to the coordinate system of this simplex.<br/> |
