#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[Square](Square.md 'BoSSS.Foundation.Grid.RefElements.Square')
## Square.TransformFaceCoordinates(int, MultidimensionalArray, MultidimensionalArray) Method
transforms some vertices ([EdgeVertices](Square_TransformFaceCoordinates_0xevs2p6XrdA7Mk2BHM0Gg.md#BoSSS_Foundation_Grid_RefElements_Square_TransformFaceCoordinates(int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_EdgeVertices 'BoSSS.Foundation.Grid.RefElements.Square.TransformFaceCoordinates(int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray).EdgeVertices')) from the local 1D-coordinate system of either  
the top, bottom, left or right edge to the local coordinate system of the square;  
```csharp
public override void TransformFaceCoordinates(int EdgeIndex, ilPSP.MultidimensionalArray EdgeVertices, ilPSP.MultidimensionalArray VolumeVertices);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_RefElements_Square_TransformFaceCoordinates(int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_EdgeIndex'></a>
`EdgeIndex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
0, 1, 2, or 3; [Edge](Square_Edge.md 'BoSSS.Foundation.Grid.RefElements.Square.Edge')
  
<a name='BoSSS_Foundation_Grid_RefElements_Square_TransformFaceCoordinates(int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_EdgeVertices'></a>
`EdgeVertices` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
input;
  
<a name='BoSSS_Foundation_Grid_RefElements_Square_TransformFaceCoordinates(int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_VolumeVertices'></a>
`VolumeVertices` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
output;
  
