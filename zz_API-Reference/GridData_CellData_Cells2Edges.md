#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData').[CellData](GridData_CellData.md 'BoSSS.Foundation.Grid.Classic.GridData.CellData')
## GridData.CellData.Cells2Edges Property
Which edges (see [CellIndices](GridData_EdgeData_CellIndices.md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData.CellIndices')) bound to  
which cells? <br />  
- 1st index: local cell index <em>j</em>, only local updated<br />  
- 2nd index: collection, order is arbitrary; <br />  
- content <em>e</em>:   
  If <em>e</em> is positive, then cell <em>j</em> is the first  
  (IN) cell of edge <em>e - 1</em>. Otherwise, if <em>e</em> is  
  negative, then cell <em>j</em> is the second (OUT) cell of edge  
  <em>-e - 1</em>.  
```csharp
public int[][] Cells2Edges { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')

Implements [Cells2Edges](ILogicalCellData_Cells2Edges.md 'BoSSS.Foundation.Grid.ILogicalCellData.Cells2Edges')  
### Remarks
Note: the second index does NOT correlate with the face index  
of the cell. This is because, in the case of hanging nodes, the  
number of edges that bound to one cell is not equal to the  
number of faces, i.e., more than one edge is associated with  
one face.  
