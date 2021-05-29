#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## SubGridBoundaryModes Enum
Options for the treatment of edges at the boundary of a  
[SubGrid](SubGrid.md 'BoSSS.Foundation.Grid.SubGrid').  
```csharp
public enum SubGridBoundaryModes

```
#### Fields
<a name='BoSSS_Foundation_SubGridBoundaryModes_BoundaryEdge'></a>
`BoundaryEdge` 0  
Treats the edge as a real boundary edge (i.e., will use the  
boundary conditions defined by the flux function)  
  
<a name='BoSSS_Foundation_SubGridBoundaryModes_InnerEdge'></a>
`InnerEdge` 1  
Treats the edge as a standard inner edge (i.e., the inner edge  
flux will be evaluated as for any other inenr edge)  
  
<a name='BoSSS_Foundation_SubGridBoundaryModes_InnerEdgeLTS'></a>
`InnerEdgeLTS` 3  
Treats the edge as a standard inner edge (i.e., the inner edge  
flux will be evaluated as for any other inenr edge), but saves   
also the fluxes across these edges (needed for LocalTimeStepping)  
  
<a name='BoSSS_Foundation_SubGridBoundaryModes_OpenBoundary'></a>
`OpenBoundary` 2  
Treats the edge as an <i>open boundary</i> of the domain (i.e.,  
the inner edge flux will be used, but using the same values for  
the variables at both sides of the edge).  
  
