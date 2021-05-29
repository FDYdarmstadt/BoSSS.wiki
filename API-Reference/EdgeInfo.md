#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid')
## EdgeInfo Enum
Additional information  
```csharp
public enum EdgeInfo

```
#### Fields
<a name='BoSSS_Foundation_Grid_EdgeInfo_AllOn'></a>
`AllOn` -1  
All flags on, implementing this ensures that the enum   
is compiled using 32 bits.  
  
<a name='BoSSS_Foundation_Grid_EdgeInfo_Boundary'></a>
`Boundary` 32  
edge is located on the boundary of the computational domain  
  
<a name='BoSSS_Foundation_Grid_EdgeInfo_Cell1_Nonconformal'></a>
`Cell1_Nonconformal` 4  
The edge is aligned to cell 1 (in-cell) in a non-conformal manner (hanging nodes).  
If this is _not_ set, the edge covers an entire face of the corresponding cell.  
  
<a name='BoSSS_Foundation_Grid_EdgeInfo_Cell2_Nonconformal'></a>
`Cell2_Nonconformal` 8  
the edge is aligned to cell 2 (out-cell) in a non-conformal manner (hanging nodes).  
If this is _not_ set, the edge covers an entire face of the corresponding cell.  
  
<a name='BoSSS_Foundation_Grid_EdgeInfo_Default'></a>
`Default` 0  
edge with nothing special  
  
<a name='BoSSS_Foundation_Grid_EdgeInfo_EdgeIsAffineLinear'></a>
`EdgeIsAffineLinear` 16  
the transformation from the edge to the global coordinate  
system is affine-linear. In this case, also the normal  
vector is constant along the edge.  
  
<a name='BoSSS_Foundation_Grid_EdgeInfo_EdgeSimplexIdxMask'></a>
`EdgeSimplexIdxMask` 3  
masks the region where the reference element index for the  
edge is stored.  
  
<a name='BoSSS_Foundation_Grid_EdgeInfo_Interprocess'></a>
`Interprocess` 64  
edge is locates on the border between two MPI processes  
  
<a name='BoSSS_Foundation_Grid_EdgeInfo_IsAggregate'></a>
`IsAggregate` 128  
marks cells which are aggregated from smaller parts  
  
