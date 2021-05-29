#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IGrid_Extensions](IGrid_Extensions.md 'BoSSS.Foundation.Grid.IGrid_Extensions')
## IGrid_Extensions.DefineEdgeTags(IGrid, Func&lt;Vector,byte&gt;, string[]) Method
sets values for [CellFaceTags](Cell_CellFaceTags.md 'BoSSS.Foundation.Grid.Classic.Cell.CellFaceTags') by using a  
[EdgeTagFunc](IGrid_Extensions_DefineEdgeTags_7fHKUwFO0Ev3OzZj4JB1Dg.md#BoSSS_Foundation_Grid_IGrid_Extensions_DefineEdgeTags(BoSSS_Foundation_Grid_IGrid_System_Func_ilPSP_Vector_byte__string__)_EdgeTagFunc 'BoSSS.Foundation.Grid.IGrid_Extensions.DefineEdgeTags(BoSSS.Foundation.Grid.IGrid, System.Func&lt;ilPSP.Vector,byte&gt;, string[]).EdgeTagFunc')-function; also adds entries with empty names  
to the [EdgeTagNames](GridCommons_EdgeTagNames.md 'BoSSS.Foundation.Grid.Classic.GridCommons.EdgeTagNames')-dictionary, if the edge tag  
returned by the [EdgeTagFunc](IGrid_Extensions_DefineEdgeTags_7fHKUwFO0Ev3OzZj4JB1Dg.md#BoSSS_Foundation_Grid_IGrid_Extensions_DefineEdgeTags(BoSSS_Foundation_Grid_IGrid_System_Func_ilPSP_Vector_byte__string__)_EdgeTagFunc 'BoSSS.Foundation.Grid.IGrid_Extensions.DefineEdgeTags(BoSSS.Foundation.Grid.IGrid, System.Func&lt;ilPSP.Vector,byte&gt;, string[]).EdgeTagFunc')-function is not in  
the dictionary  
```csharp
public static void DefineEdgeTags(this BoSSS.Foundation.Grid.IGrid g, System.Func<ilPSP.Vector,byte> EdgeTagFunc, params string[] EdgeTagNamesToEnsure);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_IGrid_Extensions_DefineEdgeTags(BoSSS_Foundation_Grid_IGrid_System_Func_ilPSP_Vector_byte__string__)_g'></a>
`g` [IGrid](IGrid.md 'BoSSS.Foundation.Grid.IGrid')  
  
<a name='BoSSS_Foundation_Grid_IGrid_Extensions_DefineEdgeTags(BoSSS_Foundation_Grid_IGrid_System_Func_ilPSP_Vector_byte__string__)_EdgeTagFunc'></a>
`EdgeTagFunc` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[ilPSP.Vector](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.Vector 'ilPSP.Vector')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
  
<a name='BoSSS_Foundation_Grid_IGrid_Extensions_DefineEdgeTags(BoSSS_Foundation_Grid_IGrid_System_Func_ilPSP_Vector_byte__string__)_EdgeTagNamesToEnsure'></a>
`EdgeTagNamesToEnsure` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
