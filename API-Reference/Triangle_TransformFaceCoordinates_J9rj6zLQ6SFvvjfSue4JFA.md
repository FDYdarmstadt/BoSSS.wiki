#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[Triangle](Triangle.md 'BoSSS.Foundation.Grid.RefElements.Triangle')
## Triangle.TransformFaceCoordinates(int, MultidimensionalArray, MultidimensionalArray) Method
transforms some vertices from local edge coordinates to the local coorinate system of this  
simplex  
```csharp
public override void TransformFaceCoordinates(int FaceIndex, ilPSP.MultidimensionalArray EdgeVertices, ilPSP.MultidimensionalArray VolumeVertices);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_RefElements_Triangle_TransformFaceCoordinates(int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_FaceIndex'></a>
`FaceIndex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
specifyes the face
  
<a name='BoSSS_Foundation_Grid_RefElements_Triangle_TransformFaceCoordinates(int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_EdgeVertices'></a>
`EdgeVertices` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Input; Vertices in the local coordinate system of the edge;  
1st index: vertex index; 2nd index: spatial coordinate index, the only valid value is 0;  
  
<a name='BoSSS_Foundation_Grid_RefElements_Triangle_TransformFaceCoordinates(int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_VolumeVertices'></a>
`VolumeVertices` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
On exit, the [EdgeVertices](Triangle_TransformFaceCoordinates_J9rj6zLQ6SFvvjfSue4JFA.md#BoSSS_Foundation_Grid_RefElements_Triangle_TransformFaceCoordinates(int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_EdgeVertices 'BoSSS.Foundation.Grid.RefElements.Triangle.TransformFaceCoordinates(int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray).EdgeVertices') transformed to the local coordinate system of this simplex;  
1st index: vertex index;  
2nd index: spatial coordinate vector, valid values are 0,1;  
  
