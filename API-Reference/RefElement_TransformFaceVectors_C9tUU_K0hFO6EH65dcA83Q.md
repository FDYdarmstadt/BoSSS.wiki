#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement')
## RefElement.TransformFaceVectors(int, MultidimensionalArray, MultidimensionalArray) Method
Transforms some vectors from the local coordinate system on a face  
to the local coordinate system of the simplex  
```csharp
public void TransformFaceVectors(int FaceIndex, ilPSP.MultidimensionalArray gradientsOnFace, ilPSP.MultidimensionalArray gradientsInSimplex);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_TransformFaceVectors(int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_FaceIndex'></a>
`FaceIndex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Specifies the face
  
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_TransformFaceVectors(int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_gradientsOnFace'></a>
`gradientsOnFace` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Input; Vectors in the local coordinate system of the face;  
<list type="bullet">
  <item>
                    1st index: Vector index
                </item>
  <item>
                    2nd index: Spatial coordinate index; Range is 0 (including)
                    to max(<see cref="P:BoSSS.Foundation.Grid.RefElements.RefElement.SpatialDimension" />-1, 1) (excluding)
                </item>
</list>
  
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_TransformFaceVectors(int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_gradientsInSimplex'></a>
`gradientsInSimplex` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Output; Vectors in the local coordinate system of the element;  
<list type="bullet">
  <item>
                    1st index: Vector index    
                </item>
  <item>
                    2nd index: Spatial coordinate index; Range is 0 (including)
                    to <see cref="P:BoSSS.Foundation.Grid.RefElements.RefElement.SpatialDimension" /> (excluding)
                </item>
</list>
  
