#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IGridData_Extensions](IGridData_Extensions.md 'BoSSS.Foundation.Grid.IGridData_Extensions')
## IGridData_Extensions.LocatePoint(IGridData, double[], long, long, bool, bool, CellMask) Method
Find the cell which contains some point [pt](IGridData_Extensions_LocatePoint_B7lojhSRCdyer30c3RqSoQ.md#BoSSS_Foundation_Grid_IGridData_Extensions_LocatePoint(BoSSS_Foundation_Grid_IGridData_double___long_long_bool_bool_BoSSS_Foundation_Grid_CellMask)_pt 'BoSSS.Foundation.Grid.IGridData_Extensions.LocatePoint(BoSSS.Foundation.Grid.IGridData, double[], long, long, bool, bool, BoSSS.Foundation.Grid.CellMask).pt');  
If [pt](IGridData_Extensions_LocatePoint_B7lojhSRCdyer30c3RqSoQ.md#BoSSS_Foundation_Grid_IGridData_Extensions_LocatePoint(BoSSS_Foundation_Grid_IGridData_double___long_long_bool_bool_BoSSS_Foundation_Grid_CellMask)_pt 'BoSSS.Foundation.Grid.IGridData_Extensions.LocatePoint(BoSSS.Foundation.Grid.IGridData, double[], long, long, bool, bool, BoSSS.Foundation.Grid.CellMask).pt') is not within any cell, the cell with its  
center nearest to [pt](IGridData_Extensions_LocatePoint_B7lojhSRCdyer30c3RqSoQ.md#BoSSS_Foundation_Grid_IGridData_Extensions_LocatePoint(BoSSS_Foundation_Grid_IGridData_double___long_long_bool_bool_BoSSS_Foundation_Grid_CellMask)_pt 'BoSSS.Foundation.Grid.IGridData_Extensions.LocatePoint(BoSSS.Foundation.Grid.IGridData, double[], long, long, bool, bool, BoSSS.Foundation.Grid.CellMask).pt') is returned and in this  
case, [IsInside](IGridData_Extensions_LocatePoint_B7lojhSRCdyer30c3RqSoQ.md#BoSSS_Foundation_Grid_IGridData_Extensions_LocatePoint(BoSSS_Foundation_Grid_IGridData_double___long_long_bool_bool_BoSSS_Foundation_Grid_CellMask)_IsInside 'BoSSS.Foundation.Grid.IGridData_Extensions.LocatePoint(BoSSS.Foundation.Grid.IGridData, double[], long, long, bool, bool, BoSSS.Foundation.Grid.CellMask).IsInside') is false.  
```csharp
public static void LocatePoint(this BoSSS.Foundation.Grid.IGridData gdat, double[] pt, out long GlobalId, out long GlobalIndex, out bool IsInside, out bool OnThisProcess, BoSSS.Foundation.Grid.CellMask CM=null);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_LocatePoint(BoSSS_Foundation_Grid_IGridData_double___long_long_bool_bool_BoSSS_Foundation_Grid_CellMask)_gdat'></a>
`gdat` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
  
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_LocatePoint(BoSSS_Foundation_Grid_IGridData_double___long_long_bool_bool_BoSSS_Foundation_Grid_CellMask)_pt'></a>
`pt` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_LocatePoint(BoSSS_Foundation_Grid_IGridData_double___long_long_bool_bool_BoSSS_Foundation_Grid_CellMask)_GlobalId'></a>
`GlobalId` [System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')  
the Global ID of the found cell;  
  
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_LocatePoint(BoSSS_Foundation_Grid_IGridData_double___long_long_bool_bool_BoSSS_Foundation_Grid_CellMask)_GlobalIndex'></a>
`GlobalIndex` [System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')  
the Global index of the found cell;  
  
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_LocatePoint(BoSSS_Foundation_Grid_IGridData_double___long_long_bool_bool_BoSSS_Foundation_Grid_CellMask)_IsInside'></a>
`IsInside` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true, if [pt](IGridData_Extensions_LocatePoint_B7lojhSRCdyer30c3RqSoQ.md#BoSSS_Foundation_Grid_IGridData_Extensions_LocatePoint(BoSSS_Foundation_Grid_IGridData_double___long_long_bool_bool_BoSSS_Foundation_Grid_CellMask)_pt 'BoSSS.Foundation.Grid.IGridData_Extensions.LocatePoint(BoSSS.Foundation.Grid.IGridData, double[], long, long, bool, bool, BoSSS.Foundation.Grid.CellMask).pt') is within the cell identified by  
[GlobalId](IGridData_Extensions_LocatePoint_B7lojhSRCdyer30c3RqSoQ.md#BoSSS_Foundation_Grid_IGridData_Extensions_LocatePoint(BoSSS_Foundation_Grid_IGridData_double___long_long_bool_bool_BoSSS_Foundation_Grid_CellMask)_GlobalId 'BoSSS.Foundation.Grid.IGridData_Extensions.LocatePoint(BoSSS.Foundation.Grid.IGridData, double[], long, long, bool, bool, BoSSS.Foundation.Grid.CellMask).GlobalId');  
otherwise, false;  
  
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_LocatePoint(BoSSS_Foundation_Grid_IGridData_double___long_long_bool_bool_BoSSS_Foundation_Grid_CellMask)_OnThisProcess'></a>
`OnThisProcess` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
If true, the cell [GlobalId](IGridData_Extensions_LocatePoint_B7lojhSRCdyer30c3RqSoQ.md#BoSSS_Foundation_Grid_IGridData_Extensions_LocatePoint(BoSSS_Foundation_Grid_IGridData_double___long_long_bool_bool_BoSSS_Foundation_Grid_CellMask)_GlobalId 'BoSSS.Foundation.Grid.IGridData_Extensions.LocatePoint(BoSSS.Foundation.Grid.IGridData, double[], long, long, bool, bool, BoSSS.Foundation.Grid.CellMask).GlobalId') is located on the current MPI process.  
  
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_LocatePoint(BoSSS_Foundation_Grid_IGridData_double___long_long_bool_bool_BoSSS_Foundation_Grid_CellMask)_CM'></a>
`CM` [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
optional cell mask to restrict the search region  
  
### Remarks
This operation is relatively costly, as it needs to perform a sweep  
over all cells, it should not be used for performance-critical  
tasks.<br />  
This operation is MPI-collective, the output-values are equal on  
all MPI-processors.  
