#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## CommonParams Struct
parameter value structure for interior edges.  
```csharp
public struct CommonParams
```

| Fields | |
| :--- | :--- |
| [EdgeTag](CommonParams_EdgeTag.md 'BoSSS.Foundation.CommonParams.EdgeTag') | edge tag for the respective edge (see [BoSSS.Foundation.Grid.GridData.EdgeData.EdgeTags](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Foundation.Grid.GridData.EdgeData.EdgeTags 'BoSSS.Foundation.Grid.GridData.EdgeData.EdgeTags'))<br/>For interior edges, this is <br/>- equal to 0 on ordinary edges<br/>- greater or equal to [FIRST_PERIODIC_BC_TAG](GridCommons_FIRST_PERIODIC_BC_TAG.md 'BoSSS.Foundation.Grid.Classic.GridCommons.FIRST_PERIODIC_BC_TAG') on periodic edges<br/> |
| [GridDat](CommonParams_GridDat.md 'BoSSS.Foundation.CommonParams.GridDat') | reference to grid data structure.<br/> |
| [iEdge](CommonParams_iEdge.md 'BoSSS.Foundation.CommonParams.iEdge') | edge index (local on current MPI rank)<br/> |
| [jCellIn](CommonParams_jCellIn.md 'BoSSS.Foundation.CommonParams.jCellIn') | Index of IN-cell (local geometrical index).<br/> |
| [jCellOut](CommonParams_jCellOut.md 'BoSSS.Foundation.CommonParams.jCellOut') | Index of OUT-cell (local geometrical index).<br/> |
| [Normal](CommonParams_Normal.md 'BoSSS.Foundation.CommonParams.Normal') | normal vector<br/> |
| [Parameters_IN](CommonParams_Parameters_IN.md 'BoSSS.Foundation.CommonParams.Parameters_IN') | parameter values on IN-cell<br/> |
| [Parameters_OUT](CommonParams_Parameters_OUT.md 'BoSSS.Foundation.CommonParams.Parameters_OUT') | parameter values on OUT-cell<br/> |
| [time](CommonParams_time.md 'BoSSS.Foundation.CommonParams.time') | Physical time.<br/> |
| [X](CommonParams_X.md 'BoSSS.Foundation.CommonParams.X') | Quadrature node in global coordinates<br/> |

| Properties | |
| :--- | :--- |
| [D](CommonParams_D.md 'BoSSS.Foundation.CommonParams.D') | spatial dimension<br/> |
