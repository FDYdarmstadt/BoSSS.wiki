#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IGridData_Extensions](IGridData_Extensions.md 'BoSSS.Foundation.Grid.IGridData_Extensions')
## IGridData_Extensions.IsEdgeConformal(IGeometricalEdgeData, int, int) Method
For edge number [iedge](IGridData_Extensions_IsEdgeConformal_YFYR0sfncK09w_I_UpLjCg.md#BoSSS_Foundation_Grid_IGridData_Extensions_IsEdgeConformal(BoSSS_Foundation_Grid_IGeometricalEdgeData_int_int)_iedge 'BoSSS.Foundation.Grid.IGridData_Extensions.IsEdgeConformal(BoSSS.Foundation.Grid.IGeometricalEdgeData, int, int).iedge'), whether it is  
conformal with the adjacent cells  
```csharp
public static bool IsEdgeConformal(this BoSSS.Foundation.Grid.IGeometricalEdgeData ge, int iedge, int InOrOut);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_IsEdgeConformal(BoSSS_Foundation_Grid_IGeometricalEdgeData_int_int)_ge'></a>
`ge` [IGeometricalEdgeData](IGeometricalEdgeData.md 'BoSSS.Foundation.Grid.IGeometricalEdgeData')  
  
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_IsEdgeConformal(BoSSS_Foundation_Grid_IGeometricalEdgeData_int_int)_iedge'></a>
`iedge` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_Grid_IGridData_Extensions_IsEdgeConformal(BoSSS_Foundation_Grid_IGeometricalEdgeData_int_int)_InOrOut'></a>
`InOrOut` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
0 for IN-cell/first cell, see [IsEdgeConformalWithCell1(IGeometricalEdgeData, int)](IGridData_Extensions_IsEdgeConformalWithCell1_7o2ytCZxSsREh+vsch5kVQ.md 'BoSSS.Foundation.Grid.IGridData_Extensions.IsEdgeConformalWithCell1(BoSSS.Foundation.Grid.IGeometricalEdgeData, int)')<br />  
1 for OUT-cell/second cell, see [IsEdgeConformalWithCell2(IGeometricalEdgeData, int)](IGridData_Extensions_IsEdgeConformalWithCell2_+PRK_HOXz4re3nMqiEXROQ.md 'BoSSS.Foundation.Grid.IGridData_Extensions.IsEdgeConformalWithCell2(BoSSS.Foundation.Grid.IGeometricalEdgeData, int)')
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
