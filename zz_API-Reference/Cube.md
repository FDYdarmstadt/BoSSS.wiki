#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements')
## Cube Class
The cubic reference element, i.e. \f$ K^{\textrm{cube} } = ( -1,1 )^3 \f$.  
Dies ist ein test   
\f[  
\testBoSSSmacro  
\f]  
```csharp
public class Cube : BoSSS.Foundation.Grid.RefElements.RefElement
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement') &#129106; Cube  

| Constructors | |
| :--- | :--- |
| [Cube()](Cube_Cube().md 'BoSSS.Foundation.Grid.RefElements.Cube.Cube()') | standard constructor<br/> |

| Properties | |
| :--- | :--- |
| [Instance](Cube_Instance.md 'BoSSS.Foundation.Grid.RefElements.Cube.Instance') | Access to the single, global instance.<br/> |

| Methods | |
| :--- | :--- |
| [GetForeignElementMapping(CellType, ExchangeFormats)](Cube_GetForeignElementMapping_zNVN5tAdh32SkpcoW2y3SQ.md 'BoSSS.Foundation.Grid.RefElements.Cube.GetForeignElementMapping(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.Grid.RefElements.RefElement.ExchangeFormats)') | [GetForeignElementMapping(CellType, ExchangeFormats)](RefElement_GetForeignElementMapping_6u1xFwQJzQiQ9rVmcrvSwQ.md 'BoSSS.Foundation.Grid.RefElements.RefElement.GetForeignElementMapping(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.Grid.RefElements.RefElement.ExchangeFormats)') |
| [GetForeignElementType(CellType, ExchangeFormats, string, int)](Cube_GetForeignElementType_Ad_v31puhVi2IdRWSgRXDg.md 'BoSSS.Foundation.Grid.RefElements.Cube.GetForeignElementType(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.Grid.RefElements.RefElement.ExchangeFormats, string, int)') | [GetForeignElementType(CellType, ExchangeFormats, string, int)](RefElement_GetForeignElementType_VpaiDVGHnVGJgWiO4eWBBg.md 'BoSSS.Foundation.Grid.RefElements.RefElement.GetForeignElementType(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.Grid.RefElements.RefElement.ExchangeFormats, string, int)') |
| [GetInterpolationNodes_NonLin(CellType, NodeSet, PolynomialList, int[], int[])](Cube_GetInterpolationNodes_NonLin_sbA0JOhjBB+BI1rjrxHA9w.md 'BoSSS.Foundation.Grid.RefElements.Cube.GetInterpolationNodes_NonLin(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.NodeSet, BoSSS.Foundation.Grid.PolynomialList, int[], int[])') | [GetInterpolationNodes_NonLin(CellType, NodeSet, PolynomialList, int[], int[])](RefElement_GetInterpolationNodes_NonLin_pP0ppdhuQjotr_i77UUguQ.md 'BoSSS.Foundation.Grid.RefElements.RefElement.GetInterpolationNodes_NonLin(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.NodeSet, BoSSS.Foundation.Grid.PolynomialList, int[], int[])') |
| [GetNodeSet(int, MultidimensionalArray, int[])](Cube_GetNodeSet_yGrtg+kMrTDGDhjbd7RBZg.md 'BoSSS.Foundation.Grid.RefElements.Cube.GetNodeSet(int, ilPSP.MultidimensionalArray, int[])') | see [GetNodeSet(int, MultidimensionalArray, int[])](RefElement_GetNodeSet_6vdkgtlyW6_AQ+s1AepIsQ.md 'BoSSS.Foundation.Grid.RefElements.RefElement.GetNodeSet(int, ilPSP.MultidimensionalArray, int[])') |
| [GetSubdivision()](Cube_GetSubdivision().md 'BoSSS.Foundation.Grid.RefElements.Cube.GetSubdivision()') | partitions this cube into 8 sub-cubes of equal size;<br/> |
| [IsWithin(double[], double)](Cube_IsWithin_G8UtKVxHte9q2xMf3JGHDg.md 'BoSSS.Foundation.Grid.RefElements.Cube.IsWithin(double[], double)') | tests whether [pt](Cube_IsWithin_G8UtKVxHte9q2xMf3JGHDg.md#BoSSS_Foundation_Grid_RefElements_Cube_IsWithin(double___double)_pt 'BoSSS.Foundation.Grid.RefElements.Cube.IsWithin(double[], double).pt') is within the convex hull of<br/>vertices or not;<br/> |
| [TransformFaceCoordinates(int, MultidimensionalArray, MultidimensionalArray)](Cube_TransformFaceCoordinates_Ro39xFPU9HQyChrsgOQyRw.md 'BoSSS.Foundation.Grid.RefElements.Cube.TransformFaceCoordinates(int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray)') | transforms some vertices ([EdgeVertices](Cube_TransformFaceCoordinates_Ro39xFPU9HQyChrsgOQyRw.md#BoSSS_Foundation_Grid_RefElements_Cube_TransformFaceCoordinates(int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_EdgeVertices 'BoSSS.Foundation.Grid.RefElements.Cube.TransformFaceCoordinates(int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray).EdgeVertices')) from the local 2D-coordinate system of either<br/>the top, bottom, left, right, front or back edge (see [Edge](Cube_Edge.md 'BoSSS.Foundation.Grid.RefElements.Cube.Edge')) to the local <br/>coordinate system of the cube;<br/> |
