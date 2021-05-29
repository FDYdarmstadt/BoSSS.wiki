#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement')
## RefElement.GetNodeSet(int, MultidimensionalArray, int[]) Method
Returns a node-set   
```csharp
protected abstract void GetNodeSet(int px, out ilPSP.MultidimensionalArray Nodes, out int[] Type);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_GetNodeSet(int_ilPSP_MultidimensionalArray_int__)_px'></a>
`px` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of subdivisions in each direction.  
  
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_GetNodeSet(int_ilPSP_MultidimensionalArray_int__)_Nodes'></a>
`Nodes` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
2D-array, 1st index: node index, 2nd index: spatial direction   
  
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_GetNodeSet(int_ilPSP_MultidimensionalArray_int__)_Type'></a>
`Type` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The location of the node within the cell; <br />  
Index: node index;  
<list type="bullet">
  <item>in 1D: 0 for cells, 1 for edges</item>
  <item>in 2D: 0 for cells/volumes, 1 for edges/faces, 2 for corners</item>
  <item>in 3D: 0 for cells/volumes, 1 for faces, 2 for edges, 3 for corners</item>
</list>
  
