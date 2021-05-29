#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements')
## Square Class
a simplex [-1,1]x[-1,1] for 2D Cartesian grids;   
```csharp
public class Square : BoSSS.Foundation.Grid.RefElements.RefElement
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement') &#129106; Square  

| Constructors | |
| :--- | :--- |
| [Square()](Square_Square().md 'BoSSS.Foundation.Grid.RefElements.Square.Square()') | constructs a new square simplex<br/> |

| Properties | |
| :--- | :--- |
| [Instance](Square_Instance.md 'BoSSS.Foundation.Grid.RefElements.Square.Instance') | Access to the single, global instance.<br/> |

| Methods | |
| :--- | :--- |
| [GetForeignElementMapping(CellType, ExchangeFormats)](Square_GetForeignElementMapping_2WVM2XRfAKOAHezbzoDTCQ.md 'BoSSS.Foundation.Grid.RefElements.Square.GetForeignElementMapping(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.Grid.RefElements.RefElement.ExchangeFormats)') | [GetForeignElementMapping(CellType, ExchangeFormats)](RefElement_GetForeignElementMapping_6u1xFwQJzQiQ9rVmcrvSwQ.md 'BoSSS.Foundation.Grid.RefElements.RefElement.GetForeignElementMapping(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.Grid.RefElements.RefElement.ExchangeFormats)') |
| [GetForeignElementType(CellType, ExchangeFormats, string, int)](Square_GetForeignElementType_FoJmewMyemC9USNli6tfUw.md 'BoSSS.Foundation.Grid.RefElements.Square.GetForeignElementType(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.Grid.RefElements.RefElement.ExchangeFormats, string, int)') | [GetForeignElementType(CellType, ExchangeFormats, string, int)](RefElement_GetForeignElementType_VpaiDVGHnVGJgWiO4eWBBg.md 'BoSSS.Foundation.Grid.RefElements.RefElement.GetForeignElementType(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.Grid.RefElements.RefElement.ExchangeFormats, string, int)') |
| [GetInterpolationNodes_NonLin(CellType, NodeSet, PolynomialList, int[], int[])](Square_GetInterpolationNodes_NonLin_y9m9y8mLlyksOV8WxJJHvg.md 'BoSSS.Foundation.Grid.RefElements.Square.GetInterpolationNodes_NonLin(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.NodeSet, BoSSS.Foundation.Grid.PolynomialList, int[], int[])') | [GetInterpolationNodes_NonLin(CellType, NodeSet, PolynomialList, int[], int[])](RefElement_GetInterpolationNodes_NonLin_pP0ppdhuQjotr_i77UUguQ.md 'BoSSS.Foundation.Grid.RefElements.RefElement.GetInterpolationNodes_NonLin(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.NodeSet, BoSSS.Foundation.Grid.PolynomialList, int[], int[])') |
| [GetNodeSet(int, MultidimensionalArray, int[])](Square_GetNodeSet_RV_MFXm99NvzKlYwqljhlA.md 'BoSSS.Foundation.Grid.RefElements.Square.GetNodeSet(int, ilPSP.MultidimensionalArray, int[])') | see [GetNodeSet(int, MultidimensionalArray, int[])](RefElement_GetNodeSet_6vdkgtlyW6_AQ+s1AepIsQ.md 'BoSSS.Foundation.Grid.RefElements.RefElement.GetNodeSet(int, ilPSP.MultidimensionalArray, int[])') |
| [GetSubdivision()](Square_GetSubdivision().md 'BoSSS.Foundation.Grid.RefElements.Square.GetSubdivision()') | divides the [-1,1]x[-1,1] - square into 4 squares of equal size;<br/> |
| [IsWithin(double[], double)](Square_IsWithin_Ysgw9AwgOmj0tIaWaZpBpg.md 'BoSSS.Foundation.Grid.RefElements.Square.IsWithin(double[], double)') | tests whether [pt](Square_IsWithin_Ysgw9AwgOmj0tIaWaZpBpg.md#BoSSS_Foundation_Grid_RefElements_Square_IsWithin(double___double)_pt 'BoSSS.Foundation.Grid.RefElements.Square.IsWithin(double[], double).pt') is within the convex hull of<br/>vertices or not;<br/> |
| [TransformFaceCoordinates(int, MultidimensionalArray, MultidimensionalArray)](Square_TransformFaceCoordinates_0xevs2p6XrdA7Mk2BHM0Gg.md 'BoSSS.Foundation.Grid.RefElements.Square.TransformFaceCoordinates(int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray)') | transforms some vertices ([EdgeVertices](Square_TransformFaceCoordinates_0xevs2p6XrdA7Mk2BHM0Gg.md#BoSSS_Foundation_Grid_RefElements_Square_TransformFaceCoordinates(int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_EdgeVertices 'BoSSS.Foundation.Grid.RefElements.Square.TransformFaceCoordinates(int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray).EdgeVertices')) from the local 1D-coordinate system of either<br/>the top, bottom, left or right edge to the local coordinate system of the square;<br/> |
