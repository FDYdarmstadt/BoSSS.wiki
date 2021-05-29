#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement')
## RefElement.TransformFaceCoordinates(int, MultidimensionalArray, MultidimensionalArray) Method
transforms some vertices from local coordinates on one face to the  
local coordinate system of this simplex  
```csharp
public abstract void TransformFaceCoordinates(int FaceIndex, ilPSP.MultidimensionalArray InpVerticesOnFace, ilPSP.MultidimensionalArray OutVerticesInSimplex);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_TransformFaceCoordinates(int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_FaceIndex'></a>
`FaceIndex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
specifies the edge
  
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_TransformFaceCoordinates(int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_InpVerticesOnFace'></a>
`InpVerticesOnFace` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Input; Vertices in the local coordinate system of the face;  
1st index: vertex index; 2nd index: spatial coordinate index, range  
is 0 (including) to max([SpatialDimension](RefElement_SpatialDimension.md 'BoSSS.Foundation.Grid.RefElements.RefElement.SpatialDimension')-1, 1)  
(excluding)  
  
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_TransformFaceCoordinates(int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_OutVerticesInSimplex'></a>
`OutVerticesInSimplex` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
On exit, the [InpVerticesOnFace](RefElement_TransformFaceCoordinates_2X73D6x34onnaCIab_Wk0w.md#BoSSS_Foundation_Grid_RefElements_RefElement_TransformFaceCoordinates(int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_InpVerticesOnFace 'BoSSS.Foundation.Grid.RefElements.RefElement.TransformFaceCoordinates(int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray).InpVerticesOnFace') transformed to  
the local coordinate system of this simplex;  
1st index: vertex index;  
2nd index: spatial coordinate vector, in the range of 0 (including)  
to [SpatialDimension](RefElement_SpatialDimension.md 'BoSSS.Foundation.Grid.RefElements.RefElement.SpatialDimension') (excluding);  
  
