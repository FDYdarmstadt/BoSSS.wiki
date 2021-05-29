#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IGeometricalEdgeData](IGeometricalEdgeData.md 'BoSSS.Foundation.Grid.IGeometricalEdgeData')
## IGeometricalEdgeData.FaceIndices Property
Face index, where the numbering of faces is defined by the reference element, see e.g. [FaceToVertexIndices](RefElement_FaceToVertexIndices.md 'BoSSS.Foundation.Grid.RefElements.RefElement.FaceToVertexIndices').  
- 1st index: local edge index; resp. part index (for aggregate grids).  
- 2nd index: 0 and 1 for first and second neighbor;  
```csharp
byte[,] FaceIndices { get; }
```
#### Property Value
[System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
