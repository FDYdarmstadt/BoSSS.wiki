#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement').[SubdivisionTreeNode](RefElement_SubdivisionTreeNode.md 'BoSSS.Foundation.Grid.RefElements.RefElement.SubdivisionTreeNode')
## RefElement.SubdivisionTreeNode.GetNeighbor(int) Method
Neighbor ship information on the respective refinement level.  
```csharp
public System.Tuple<int,int> GetNeighbor(int iFace);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_SubdivisionTreeNode_GetNeighbor(int)_iFace'></a>
`iFace` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
A face index of the reference element.  
  
#### Returns
[System.Tuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')  
An pair  
- item 1: neighbor index, i.e. index into the return value of [GetLevel()](RefElement_SubdivisionTreeNode_GetLevel().md 'BoSSS.Foundation.Grid.RefElements.RefElement.SubdivisionTreeNode.GetLevel()').  
- item 2: face index of the neighbor   
Negative return values indicate that there is no neighbor at [iFace](RefElement_SubdivisionTreeNode_GetNeighbor_OyXvIMB0Gpm73_hPuATZsA.md#BoSSS_Foundation_Grid_RefElements_RefElement_SubdivisionTreeNode_GetNeighbor(int)_iFace 'BoSSS.Foundation.Grid.RefElements.RefElement.SubdivisionTreeNode.GetNeighbor(int).iFace').  
