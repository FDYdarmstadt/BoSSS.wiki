#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[Tetra](Tetra.md 'BoSSS.Foundation.Grid.RefElements.Tetra')
## Tetra.TransformFaceCoordinates(int, MultidimensionalArray, MultidimensionalArray) Method
Transforms the coordinates of the [EdgeVertices](Tetra_TransformFaceCoordinates_azLB_6eqpm0RnFRlPtAeLw.md#BoSSS_Foundation_Grid_RefElements_Tetra_TransformFaceCoordinates(int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_EdgeVertices 'BoSSS.Foundation.Grid.RefElements.Tetra.TransformFaceCoordinates(int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray).EdgeVertices')  
(which are given ins local coordinate system of the edge simplex)  
to the coordinate system of this simplex.  
```csharp
public override void TransformFaceCoordinates(int EdgeIndex, ilPSP.MultidimensionalArray EdgeVertices, ilPSP.MultidimensionalArray VolumeVertices);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_RefElements_Tetra_TransformFaceCoordinates(int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_EdgeIndex'></a>
`EdgeIndex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The [Edge](Tetra_Edge.md 'BoSSS.Foundation.Grid.RefElements.Tetra.Edge') on which [EdgeVertices](Tetra_TransformFaceCoordinates_azLB_6eqpm0RnFRlPtAeLw.md#BoSSS_Foundation_Grid_RefElements_Tetra_TransformFaceCoordinates(int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_EdgeVertices 'BoSSS.Foundation.Grid.RefElements.Tetra.TransformFaceCoordinates(int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray).EdgeVertices') are  
placed.  
  
<a name='BoSSS_Foundation_Grid_RefElements_Tetra_TransformFaceCoordinates(int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_EdgeVertices'></a>
`EdgeVertices` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
The 2D-coordinates of the vertices to be transformed  
  
<a name='BoSSS_Foundation_Grid_RefElements_Tetra_TransformFaceCoordinates(int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_VolumeVertices'></a>
`VolumeVertices` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
The result (e.g. the 3D-coordinates of the vertices)  
  
