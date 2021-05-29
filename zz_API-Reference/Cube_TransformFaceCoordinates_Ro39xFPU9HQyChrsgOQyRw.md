#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[Cube](Cube.md 'BoSSS.Foundation.Grid.RefElements.Cube')
## Cube.TransformFaceCoordinates(int, MultidimensionalArray, MultidimensionalArray) Method
transforms some vertices ([EdgeVertices](Cube_TransformFaceCoordinates_Ro39xFPU9HQyChrsgOQyRw.md#BoSSS_Foundation_Grid_RefElements_Cube_TransformFaceCoordinates(int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_EdgeVertices 'BoSSS.Foundation.Grid.RefElements.Cube.TransformFaceCoordinates(int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray).EdgeVertices')) from the local 2D-coordinate system of either  
the top, bottom, left, right, front or back edge (see [Edge](Cube_Edge.md 'BoSSS.Foundation.Grid.RefElements.Cube.Edge')) to the local   
coordinate system of the cube;  
```csharp
public override void TransformFaceCoordinates(int EdgeIndex, ilPSP.MultidimensionalArray EdgeVertices, ilPSP.MultidimensionalArray VolumeVertices);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_RefElements_Cube_TransformFaceCoordinates(int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_EdgeIndex'></a>
`EdgeIndex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
0, 1, 2, 3, 4 or 5; [Edge](Cube_Edge.md 'BoSSS.Foundation.Grid.RefElements.Cube.Edge')
  
<a name='BoSSS_Foundation_Grid_RefElements_Cube_TransformFaceCoordinates(int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_EdgeVertices'></a>
`EdgeVertices` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
input;
  
<a name='BoSSS_Foundation_Grid_RefElements_Cube_TransformFaceCoordinates(int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_VolumeVertices'></a>
`VolumeVertices` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
output;
  
