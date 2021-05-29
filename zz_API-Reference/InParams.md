#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## InParams Struct
```csharp
public struct InParams
```

| Fields | |
| :--- | :--- |
| [cj_in](InParams_cj_in.md 'BoSSS.Foundation.InParams.cj_in') | 'cj' of IN - cell: see [Grid.GridData.CellData.cj](https://docs.microsoft.com/en-us/dotnet/api/Grid.GridData.CellData.cj 'Grid.GridData.CellData.cj').<br/> |
| [cj_out](InParams_cj_out.md 'BoSSS.Foundation.InParams.cj_out') | 'cj' of OUT - cell: see [Grid.GridData.CellData.cj](https://docs.microsoft.com/en-us/dotnet/api/Grid.GridData.CellData.cj 'Grid.GridData.CellData.cj').<br/> |
| [EdgeArea](InParams_EdgeArea.md 'BoSSS.Foundation.InParams.EdgeArea') | area (to be more exact: (D-1) - dimensional measure) of the edge<br/> |
| [EdgeTag](InParams_EdgeTag.md 'BoSSS.Foundation.InParams.EdgeTag') | edge tag<br/> |
| [h_max_edge](InParams_h_max_edge.md 'BoSSS.Foundation.InParams.h_max_edge') | maximum length of any line within edge simplex<br/> |
| [h_max_in](InParams_h_max_in.md 'BoSSS.Foundation.InParams.h_max_in') | maximum length of any line within in IN - cell;<br/> |
| [h_max_out](InParams_h_max_out.md 'BoSSS.Foundation.InParams.h_max_out') | maximum length of any line within in OUT - cell;<br/>(invalid for border edges);<br/> |
| [h_min_edge](InParams_h_min_edge.md 'BoSSS.Foundation.InParams.h_min_edge') | minimum length of any line within edge simplex<br/> |
| [h_min_in](InParams_h_min_in.md 'BoSSS.Foundation.InParams.h_min_in') | minimum length of any line within in IN - cell;<br/> |
| [h_min_out](InParams_h_min_out.md 'BoSSS.Foundation.InParams.h_min_out') | minimum length of any line within in OUT - cell;<br/>(invalid for border edges);<br/> |
| [jCellIn](InParams_jCellIn.md 'BoSSS.Foundation.InParams.jCellIn') | local cell index for IN - cell;<br/> |
| [jCellOut](InParams_jCellOut.md 'BoSSS.Foundation.InParams.jCellOut') | local cell index for OUT - cell;<br/>(invalid for border edges);<br/> |
| [jEdge](InParams_jEdge.md 'BoSSS.Foundation.InParams.jEdge') | local edge index<br/> |
| [normal](InParams_normal.md 'BoSSS.Foundation.InParams.normal') | normal vector, pointing from IN- to OUT-cell;<br /><br/>index: spatial direction.<br/> |
| [ParameterValuesIn](InParams_ParameterValuesIn.md 'BoSSS.Foundation.InParams.ParameterValuesIn') | values of parameters in IN - cell; values are sorted according to [ParameterOrdering](IEquationComponent_ParameterOrdering.md 'BoSSS.Foundation.IEquationComponent.ParameterOrdering');<br/> |
| [ParameterValuesOut](InParams_ParameterValuesOut.md 'BoSSS.Foundation.InParams.ParameterValuesOut') | values of parameters in OUT - cell; values are sorted according to [ParameterOrdering](IEquationComponent_ParameterOrdering.md 'BoSSS.Foundation.IEquationComponent.ParameterOrdering');<br/> |
| [SubGridBoundary](InParams_SubGridBoundary.md 'BoSSS.Foundation.InParams.SubGridBoundary') | true if integrating over an edge that is on the boundary of the subgrid<br/> |
| [SurfaceAreaIn](InParams_SurfaceAreaIn.md 'BoSSS.Foundation.InParams.SurfaceAreaIn') | area (to be more exact: (D-1) - dimensional measure) of boundary the IN - cell<br/> |
| [SurfaceAreaOut](InParams_SurfaceAreaOut.md 'BoSSS.Foundation.InParams.SurfaceAreaOut') | area (to be more exact: (D-1) - dimensional measure) of boundary the OUT - cell<br/> |
| [VolumeIn](InParams_VolumeIn.md 'BoSSS.Foundation.InParams.VolumeIn') | volume (to be more exact: D - dimensional measure) of the IN - cell<br/> |
| [VolumeOut](InParams_VolumeOut.md 'BoSSS.Foundation.InParams.VolumeOut') | volume (to be more exact: D - dimensional measure) of the OUT - cell<br/> |
| [X](InParams_X.md 'BoSSS.Foundation.InParams.X') | spatial position in space, at which flux should be evaluated<br/> |
