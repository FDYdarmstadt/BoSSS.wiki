#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement')
## RefElement.GetNodeSet(int, NodeSet, int[], int[], int[]) Method
Returns a node-set   
```csharp
public virtual void GetNodeSet(int P, out BoSSS.Foundation.NodeSet Nodes, out int[] Type, out int[] EntityIndex, params int[] TypeFilter);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_GetNodeSet(int_BoSSS_Foundation_NodeSet_int___int___int__)_P'></a>
`P` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of subdivisions in each direction, along one edge.  
  
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_GetNodeSet(int_BoSSS_Foundation_NodeSet_int___int___int__)_Nodes'></a>
`Nodes` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
2D-array, 1st index: node index, 2nd index: spatial direction   
  
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_GetNodeSet(int_BoSSS_Foundation_NodeSet_int___int___int__)_Type'></a>
`Type` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The location of the node within the cell; <br />  
Index: node index;  
<list type="bullet">
  <item>in 1D: 0 for cells (volume nodes, volume is 1D), 1 for vertices (vertex nodes, faces are 0D, i.e. points or vertices)</item>
  <item>in 2D: 0 for cells (volume nodes, volume is 2D), <br />
                         1 for edges (face nodes, faces are 1D, i.e. lines),  <br />
                         2 for corners (in 2D the vertices correlate with the co-faces, i.e. 0D objects)</item>
  <item>in 3D: 0 for cells (volume nodes, volume is 3D), <br />
                         1 for faces (face nodes, the faces are 2D - polygons, e.g. rectangles or triangles),<br />
                         2 for edges (co-face nodes: co-faces are the edges of the faces; these are lines) <br />
                         3 for corners (etc.) </item>
</list>
  
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_GetNodeSet(int_BoSSS_Foundation_NodeSet_int___int___int__)_EntityIndex'></a>
`EntityIndex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
If the k-th node is   
<list type="bullet">
  <item>a type 0 nodes, i.e. a cell node, <paramref name="EntityIndex" />[k] is always 0.</item>
  <item>a face node, <paramref name="EntityIndex" />[k] is the index of the face within this reference element.</item>
  <item>a co-face node, <paramref name="EntityIndex" />[k] is the index of the co-face within this reference element</item>
  <item>a vertex node, <paramref name="EntityIndex" />[k] is the index of the vertex within this reference element</item>
</list>
  
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_GetNodeSet(int_BoSSS_Foundation_NodeSet_int___int___int__)_TypeFilter'></a>
`TypeFilter` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Node types (see [Type](RefElement_GetNodeSet_Pi+pQ357ftcLEtJVfk7luw.md#BoSSS_Foundation_Grid_RefElements_RefElement_GetNodeSet(int_BoSSS_Foundation_NodeSet_int___int___int__)_Type 'BoSSS.Foundation.Grid.RefElements.RefElement.GetNodeSet(int, BoSSS.Foundation.NodeSet, int[], int[], int[]).Type')) which should be filtered OUT, i.e. nodes with types in [TypeFilter](RefElement_GetNodeSet_Pi+pQ357ftcLEtJVfk7luw.md#BoSSS_Foundation_Grid_RefElements_RefElement_GetNodeSet(int_BoSSS_Foundation_NodeSet_int___int___int__)_TypeFilter 'BoSSS.Foundation.Grid.RefElements.RefElement.GetNodeSet(int, BoSSS.Foundation.NodeSet, int[], int[], int[]).TypeFilter') will be omitted.  
  
