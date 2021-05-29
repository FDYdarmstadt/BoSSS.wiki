#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement').[SubdivisionTreeNode](RefElement_SubdivisionTreeNode.md 'BoSSS.Foundation.Grid.RefElements.RefElement.SubdivisionTreeNode')
## RefElement.SubdivisionTreeNode.GlobalVertice Property
Global vertex list of the whole subdivision tree.  
<list type="bullet">
  <item>1st index: global Vertex index</item>
  <item>2nd index: spatial dimension</item>
</list>
```csharp
public BoSSS.Foundation.NodeSet GlobalVertice { get; }
```
#### Property Value
[NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')
### Remarks
The returned object is reference-equal for all object in the   
subdivision tree.  
