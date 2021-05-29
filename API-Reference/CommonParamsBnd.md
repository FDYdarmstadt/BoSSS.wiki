#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## CommonParamsBnd Struct
parameter value structure for boundary edges.  
```csharp
public struct CommonParamsBnd
```

| Fields | |
| :--- | :--- |
| [EdgeTag](CommonParamsBnd_EdgeTag.md 'BoSSS.Foundation.CommonParamsBnd.EdgeTag') | edge tag for the respective edge (see [BoSSS.Foundation.Grid.GridData.EdgeData.EdgeTags](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Foundation.Grid.GridData.EdgeData.EdgeTags 'BoSSS.Foundation.Grid.GridData.EdgeData.EdgeTags')).<br/> |
| [GridDat](CommonParamsBnd_GridDat.md 'BoSSS.Foundation.CommonParamsBnd.GridDat') | reference to grid data structure.<br/> |
| [iEdge](CommonParamsBnd_iEdge.md 'BoSSS.Foundation.CommonParamsBnd.iEdge') | edge index (local on current MPI rank)<br/> |
| [Normal](CommonParamsBnd_Normal.md 'BoSSS.Foundation.CommonParamsBnd.Normal') | normal vector<br/> |
| [Parameters_IN](CommonParamsBnd_Parameters_IN.md 'BoSSS.Foundation.CommonParamsBnd.Parameters_IN') | parameter values on IN-cell<br/> |
| [time](CommonParamsBnd_time.md 'BoSSS.Foundation.CommonParamsBnd.time') | Physical time.<br/> |
| [X](CommonParamsBnd_X.md 'BoSSS.Foundation.CommonParamsBnd.X') | Quadrature node in global coordinates<br/> |

| Properties | |
| :--- | :--- |
| [D](CommonParamsBnd_D.md 'BoSSS.Foundation.CommonParamsBnd.D') | spatial dimension<br/> |
| [jCellIn](CommonParamsBnd_jCellIn.md 'BoSSS.Foundation.CommonParamsBnd.jCellIn') | Index of IN-cell (local geometrical index).<br/> |
