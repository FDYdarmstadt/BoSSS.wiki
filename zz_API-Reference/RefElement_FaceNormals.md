#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement')
## RefElement.FaceNormals Property
Normal vectors on all faces;<br />  
1st index: face index, in the range of 0 to [NoOfFaces](RefElement_NoOfFaces.md 'BoSSS.Foundation.Grid.RefElements.RefElement.NoOfFaces');<br />  
2nd index: spatial dimension, in the range of 0 (including) to  
[SpatialDimension](RefElement_SpatialDimension.md 'BoSSS.Foundation.Grid.RefElements.RefElement.SpatialDimension') (excluding)  
```csharp
public ilPSP.MultidimensionalArray FaceNormals { get; }
```
#### Property Value
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')
