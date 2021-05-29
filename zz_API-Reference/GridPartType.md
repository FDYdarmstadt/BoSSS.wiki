#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid')
## GridPartType Enum
methods to compute/define a grid distribution  
```csharp
public enum GridPartType

```
#### Fields
<a name='BoSSS_Foundation_Grid_GridPartType_clusterHilbert'></a>
`clusterHilbert` 2  
Partitioning according to space-filling clusterHilbert curve considering Clusters, ...  
  
<a name='BoSSS_Foundation_Grid_GridPartType_Hilbert'></a>
`Hilbert` 3  
Partitioning according to space-filling clusterHilbert curve, direct Costmapping ...  
  
<a name='BoSSS_Foundation_Grid_GridPartType_METIS'></a>
`METIS` 5  
Use [METIS](GridPartType.md#BoSSS_Foundation_Grid_GridPartType_METIS 'BoSSS.Foundation.Grid.GridPartType.METIS') (serial partitioning)  
  
<a name='BoSSS_Foundation_Grid_GridPartType_none'></a>
`none` 4  
leave grid as it is; The first J/P cells will be on first processor, ...  
  
<a name='BoSSS_Foundation_Grid_GridPartType_ParMETIS'></a>
`ParMETIS` 0  
use [ParMETIS](GridPartType.md#BoSSS_Foundation_Grid_GridPartType_ParMETIS 'BoSSS.Foundation.Grid.GridPartType.ParMETIS') (parallel partitioning)  
  
<a name='BoSSS_Foundation_Grid_GridPartType_Predefined'></a>
`Predefined` 1  
Predefined partition.  
  
