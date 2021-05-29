#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement').[SubdivisionTreeNode](RefElement_SubdivisionTreeNode.md 'BoSSS.Foundation.Grid.RefElements.RefElement.SubdivisionTreeNode')
## RefElement.SubdivisionTreeNode.InitializeTrafo() Method
initializes [Trafo2Parrent](RefElement_SubdivisionTreeNode_Trafo2Parrent.md 'BoSSS.Foundation.Grid.RefElements.RefElement.SubdivisionTreeNode.Trafo2Parrent') and [Trafo2Root](RefElement_SubdivisionTreeNode_Trafo2Root.md 'BoSSS.Foundation.Grid.RefElements.RefElement.SubdivisionTreeNode.Trafo2Root');<br />  
Therefore, it is required that [m_Parrent](RefElement_SubdivisionTreeNode_m_Parrent.md 'BoSSS.Foundation.Grid.RefElements.RefElement.SubdivisionTreeNode.m_Parrent') and [Vertices](RefElement_SubdivisionTreeNode_Vertices.md 'BoSSS.Foundation.Grid.RefElements.RefElement.SubdivisionTreeNode.Vertices')  
are correctly initialized. <br />  
If [m_Parrent](RefElement_SubdivisionTreeNode_m_Parrent.md 'BoSSS.Foundation.Grid.RefElements.RefElement.SubdivisionTreeNode.m_Parrent') is null, the transformations are set to be the idenity;  
```csharp
private void InitializeTrafo();
```
