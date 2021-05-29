#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[Line](Line.md 'BoSSS.Foundation.Grid.RefElements.Line')
## Line.TransformFaceCoordinates(int, MultidimensionalArray, MultidimensionalArray) Method
transforms some vertices from local edge coordinates to the local coorinate system of this  
simplex  
```csharp
public override void TransformFaceCoordinates(int EdgeIndex, ilPSP.MultidimensionalArray EdgeVertices, ilPSP.MultidimensionalArray VolumeVertices);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_RefElements_Line_TransformFaceCoordinates(int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_EdgeIndex'></a>
`EdgeIndex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
specifyes the edge; [Edge](Line_Edge.md 'BoSSS.Foundation.Grid.RefElements.Line.Edge')
  
<a name='BoSSS_Foundation_Grid_RefElements_Line_TransformFaceCoordinates(int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_EdgeVertices'></a>
`EdgeVertices` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Input; Vertices in the local coordinate system of the edge;  
1st index: vertex index; 2nd index: spatial coordinate index, the only valid index is 0;  
  
<a name='BoSSS_Foundation_Grid_RefElements_Line_TransformFaceCoordinates(int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_VolumeVertices'></a>
`VolumeVertices` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
On exit, the [EdgeVertices](Line_TransformFaceCoordinates_Q2f0IoFlmkN0mv0kaw+Zkw.md#BoSSS_Foundation_Grid_RefElements_Line_TransformFaceCoordinates(int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_EdgeVertices 'BoSSS.Foundation.Grid.RefElements.Line.TransformFaceCoordinates(int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray).EdgeVertices') transformed to the local coordinate system of this simplex;  
  
