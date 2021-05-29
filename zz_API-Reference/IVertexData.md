#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid')
## IVertexData Interface
Vertices/Nodes of the mesh  
```csharp
public interface IVertexData
```

Derived  
&#8627; [VertexData](GridData_VertexData.md 'BoSSS.Foundation.Grid.Classic.GridData.VertexData')  

| Properties | |
| :--- | :--- |
| [Coordinates](IVertexData_Coordinates.md 'BoSSS.Foundation.Grid.IVertexData.Coordinates') | - 1st index/row index: vertex index <br/>- 2nd index: spatial dimension<br/> |
| [VerticeToCell](IVertexData_VerticeToCell.md 'BoSSS.Foundation.Grid.IVertexData.VerticeToCell') | For each vertex, the local indices of the adjacent cells;<br/> - 1st index: local vertex index<br/> - 2nd index: collection<br/> |
