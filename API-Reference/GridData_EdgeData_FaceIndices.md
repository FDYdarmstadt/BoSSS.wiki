#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData').[EdgeData](GridData_EdgeData.md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData')
## GridData.EdgeData.FaceIndices Property
Face index, where the numbering of faces is defined by the reference element, see e.g. [FaceToVertexIndices](RefElement_FaceToVertexIndices.md 'BoSSS.Foundation.Grid.RefElements.RefElement.FaceToVertexIndices').  
- 1st index: local edge index;   
- 2nd index: 0 and 1 for first and second neighbor;  
```csharp
public byte[,] FaceIndices { get; set; }
```
#### Property Value
[System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')

Implements [FaceIndices](IGeometricalEdgeData_FaceIndices.md 'BoSSS.Foundation.Grid.IGeometricalEdgeData.FaceIndices')  
### Remarks
Example: let be [FaceIndices](GridData_EdgeData_FaceIndices.md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData.FaceIndices')[i,0] = 1 and  
[FaceIndices](GridData_EdgeData_FaceIndices.md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData.FaceIndices')[i,1] = 1 and  
[CellIndices](GridData_EdgeData_CellIndices.md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData.CellIndices')[i,0] = 123 and  
[CellIndices](GridData_EdgeData_CellIndices.md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData.CellIndices')[i,1] = 321; Then edge i is on the 1st  
face of cell 123 and also on the 1st edge of cell 321; If edge  
i lies on a border entry [i,1] is negative;  
