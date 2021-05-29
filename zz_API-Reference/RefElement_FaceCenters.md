#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement')
## RefElement.FaceCenters Property
Geometric center of all faces; <br />  
1st index: face index, in the range of 0 to [NoOfFaces](RefElement_NoOfFaces.md 'BoSSS.Foundation.Grid.RefElements.RefElement.NoOfFaces'); <br />  
2nd index: spatial dimension, in the range of 0 (including) to  
[SpatialDimension](RefElement_SpatialDimension.md 'BoSSS.Foundation.Grid.RefElements.RefElement.SpatialDimension') (excluding)  
```csharp
public BoSSS.Foundation.NodeSet FaceCenters { get; }
```
#### Property Value
[NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')
