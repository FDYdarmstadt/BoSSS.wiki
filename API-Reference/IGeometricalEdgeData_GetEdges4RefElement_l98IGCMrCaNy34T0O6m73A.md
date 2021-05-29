#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IGeometricalEdgeData](IGeometricalEdgeData.md 'BoSSS.Foundation.Grid.IGeometricalEdgeData')
## IGeometricalEdgeData.GetEdges4RefElement(RefElement) Method
For each (edge) reference element, this method provides a  
mask containing all cells which are mapped from the specific  
reference element.  
```csharp
BoSSS.Foundation.Grid.EdgeMask GetEdges4RefElement(BoSSS.Foundation.Grid.RefElements.RefElement Kref);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_IGeometricalEdgeData_GetEdges4RefElement(BoSSS_Foundation_Grid_RefElements_RefElement)_Kref'></a>
`Kref` [RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement')  
Reference element for edges.  
  
#### Returns
[EdgeMask](EdgeMask.md 'BoSSS.Foundation.Grid.EdgeMask')  
