#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IGrid](IGrid.md 'BoSSS.Foundation.Grid.IGrid')
## IGrid.Redistribute(IDatabaseDriver, GridPartType, string) Method
Driver method for grid redistribution; this includes   
- computing a new partition   
- application of the partition to this grid, i.e. invocation off [RedistributeGrid(int[])](IGrid_RedistributeGrid_RCs6SAu3YJNN30qY6sUNEw.md 'BoSSS.Foundation.Grid.IGrid.RedistributeGrid(int[])')
```csharp
void Redistribute(BoSSS.Foundation.IO.IDatabaseDriver iom, BoSSS.Foundation.Grid.GridPartType method, string PartOptions);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_IGrid_Redistribute(BoSSS_Foundation_IO_IDatabaseDriver_BoSSS_Foundation_Grid_GridPartType_string)_iom'></a>
`iom` [IDatabaseDriver](IDatabaseDriver.md 'BoSSS.Foundation.IO.IDatabaseDriver')  
  
<a name='BoSSS_Foundation_Grid_IGrid_Redistribute(BoSSS_Foundation_IO_IDatabaseDriver_BoSSS_Foundation_Grid_GridPartType_string)_method'></a>
`method` [GridPartType](GridPartType.md 'BoSSS.Foundation.Grid.GridPartType')  
  
<a name='BoSSS_Foundation_Grid_IGrid_Redistribute(BoSSS_Foundation_IO_IDatabaseDriver_BoSSS_Foundation_Grid_GridPartType_string)_PartOptions'></a>
`PartOptions` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
