#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[ILogicalCellData](ILogicalCellData.md 'BoSSS.Foundation.Grid.ILogicalCellData')
## ILogicalCellData.Cells2Edges Property
Which edges (see [CellIndices](ILogicalEdgeData_CellIndices.md 'BoSSS.Foundation.Grid.ILogicalEdgeData.CellIndices')) bound to which cells?   
- 1st index: local cell index <em>j</em>, only local updated  
- 2nd index: collection, order is arbitrary;   
- content <em>e</em>: If <em>e</em> is positive, then cell <em>j</em> is the first  
  (IN) cell of edge <em>e - 1</em>. Otherwise, if <em>e</em> is  
  negative, then cell <em>j</em> is the second (OUT) cell of edge <em>-e - 1</em>.  
```csharp
int[][] Cells2Edges { get; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
### Remarks
Note: the second index does NOT correlate with the face index  
of the cell. This is because, in the case of hanging nodes, the  
number of edges that bound to one cell is not equal to the  
number of faces, i.e., more than one edge is associated with  
one face.  
