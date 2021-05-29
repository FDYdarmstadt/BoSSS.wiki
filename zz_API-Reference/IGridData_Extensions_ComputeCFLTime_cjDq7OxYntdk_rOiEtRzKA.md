#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IGridData_Extensions](IGridData_Extensions.md 'BoSSS.Foundation.Grid.IGridData_Extensions')
## IGridData_Extensions.ComputeCFLTime&lt;T&gt;(IGridData, IEnumerable&lt;T&gt;, double, CellMask) Method
computes a global time-step length ("delta t") according to the   
Courant-Friedrichs-Lax - criterion, based on a velocity  
vector ([velvect](IGridData_Extensions_ComputeCFLTime_cjDq7OxYntdk_rOiEtRzKA.md#BoSSS_Foundation_Grid_IGridData_Extensions_ComputeCFLTime_T_(BoSSS_Foundation_Grid_IGridData_System_Collections_Generic_IEnumerable_T__double_BoSSS_Foundation_Grid_CellMask)_velvect 'BoSSS.Foundation.Grid.IGridData_Extensions.ComputeCFLTime&lt;T&gt;(BoSSS.Foundation.Grid.IGridData, System.Collections.Generic.IEnumerable&lt;T&gt;, double, BoSSS.Foundation.Grid.CellMask).velvect')) and the cell size  
this.[Cells](https://docs.microsoft.com/en-us/dotnet/api/Cells 'Cells').[CellData.h_min](https://docs.microsoft.com/en-us/dotnet/api/CellData.h_min 'CellData.h_min');  
```csharp
public static double ComputeCFLTime<T>(this BoSSS.Foundation.Grid.IGridData __gdat, System.Collections.Generic.IEnumerable<T> velvect, double max, BoSSS.Foundation.Grid.CellMask cm=null)
    where T : BoSSS.Foundation.DGField;
```
#### Type parameters
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_ComputeCFLTime_T_(BoSSS_Foundation_Grid_IGridData_System_Collections_Generic_IEnumerable_T__double_BoSSS_Foundation_Grid_CellMask)_T'></a>
`T`  
  
#### Parameters
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_ComputeCFLTime_T_(BoSSS_Foundation_Grid_IGridData_System_Collections_Generic_IEnumerable_T__double_BoSSS_Foundation_Grid_CellMask)___gdat'></a>
`__gdat` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
  
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_ComputeCFLTime_T_(BoSSS_Foundation_Grid_IGridData_System_Collections_Generic_IEnumerable_T__double_BoSSS_Foundation_Grid_CellMask)_velvect'></a>
`velvect` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](IGridData_Extensions_ComputeCFLTime_cjDq7OxYntdk_rOiEtRzKA.md#BoSSS_Foundation_Grid_IGridData_Extensions_ComputeCFLTime_T_(BoSSS_Foundation_Grid_IGridData_System_Collections_Generic_IEnumerable_T__double_BoSSS_Foundation_Grid_CellMask)_T 'BoSSS.Foundation.Grid.IGridData_Extensions.ComputeCFLTime&lt;T&gt;(BoSSS.Foundation.Grid.IGridData, System.Collections.Generic.IEnumerable&lt;T&gt;, double, BoSSS.Foundation.Grid.CellMask).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
components of a velocity vector  
  
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_ComputeCFLTime_T_(BoSSS_Foundation_Grid_IGridData_System_Collections_Generic_IEnumerable_T__double_BoSSS_Foundation_Grid_CellMask)_max'></a>
`max` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
an upper maximum for the return value; This is useful if the velocity  
defined by [velvect](IGridData_Extensions_ComputeCFLTime_cjDq7OxYntdk_rOiEtRzKA.md#BoSSS_Foundation_Grid_IGridData_Extensions_ComputeCFLTime_T_(BoSSS_Foundation_Grid_IGridData_System_Collections_Generic_IEnumerable_T__double_BoSSS_Foundation_Grid_CellMask)_velvect 'BoSSS.Foundation.Grid.IGridData_Extensions.ComputeCFLTime&lt;T&gt;(BoSSS.Foundation.Grid.IGridData, System.Collections.Generic.IEnumerable&lt;T&gt;, double, BoSSS.Foundation.Grid.CellMask).velvect') is 0 or very small everywhere;  
  
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_ComputeCFLTime_T_(BoSSS_Foundation_Grid_IGridData_System_Collections_Generic_IEnumerable_T__double_BoSSS_Foundation_Grid_CellMask)_cm'></a>
`cm` [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
optional restriction of domain.  
  
#### Returns
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
the minimum (over all cells j in all processes) of [CellData.h_min](https://docs.microsoft.com/en-us/dotnet/api/CellData.h_min 'CellData.h_min')[j]  
over v, where v is the Euclidean norm of a vector build from   
[velvect](IGridData_Extensions_ComputeCFLTime_cjDq7OxYntdk_rOiEtRzKA.md#BoSSS_Foundation_Grid_IGridData_Extensions_ComputeCFLTime_T_(BoSSS_Foundation_Grid_IGridData_System_Collections_Generic_IEnumerable_T__double_BoSSS_Foundation_Grid_CellMask)_velvect 'BoSSS.Foundation.Grid.IGridData_Extensions.ComputeCFLTime&lt;T&gt;(BoSSS.Foundation.Grid.IGridData, System.Collections.Generic.IEnumerable&lt;T&gt;, double, BoSSS.Foundation.Grid.CellMask).velvect');  
This vector is evaluated at cell center and all cell vertices.  
The return value is the same on all processes;  
