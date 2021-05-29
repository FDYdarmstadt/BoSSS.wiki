#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IGrid_Extensions](IGrid_Extensions.md 'BoSSS.Foundation.Grid.IGrid_Extensions')
## IGrid_Extensions.DefineEdgeTags(IGrid, Func&lt;double[],byte&gt;) Method
sets values for [CellFaceTags](Cell_CellFaceTags.md 'BoSSS.Foundation.Grid.Classic.Cell.CellFaceTags') by using a  
[EdgeTagFunc](IGrid_Extensions_DefineEdgeTags_FAY9Bt3SvrVoGv6abUDDdQ.md#BoSSS_Foundation_Grid_IGrid_Extensions_DefineEdgeTags(BoSSS_Foundation_Grid_IGrid_System_Func_double___byte_)_EdgeTagFunc 'BoSSS.Foundation.Grid.IGrid_Extensions.DefineEdgeTags(BoSSS.Foundation.Grid.IGrid, System.Func&lt;double[],byte&gt;).EdgeTagFunc')-function; also adds entries with empty names  
to the [EdgeTagNames](IGridData_EdgeTagNames.md 'BoSSS.Foundation.Grid.IGridData.EdgeTagNames')-dictionary, if the edge tag  
returned by the [EdgeTagFunc](IGrid_Extensions_DefineEdgeTags_FAY9Bt3SvrVoGv6abUDDdQ.md#BoSSS_Foundation_Grid_IGrid_Extensions_DefineEdgeTags(BoSSS_Foundation_Grid_IGrid_System_Func_double___byte_)_EdgeTagFunc 'BoSSS.Foundation.Grid.IGrid_Extensions.DefineEdgeTags(BoSSS.Foundation.Grid.IGrid, System.Func&lt;double[],byte&gt;).EdgeTagFunc')-function is not in  
the dictionary  
```csharp
public static void DefineEdgeTags(this BoSSS.Foundation.Grid.IGrid g, System.Func<double[],byte> EdgeTagFunc);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_IGrid_Extensions_DefineEdgeTags(BoSSS_Foundation_Grid_IGrid_System_Func_double___byte_)_g'></a>
`g` [IGrid](IGrid.md 'BoSSS.Foundation.Grid.IGrid')  
  
<a name='BoSSS_Foundation_Grid_IGrid_Extensions_DefineEdgeTags(BoSSS_Foundation_Grid_IGrid_System_Func_double___byte_)_EdgeTagFunc'></a>
`EdgeTagFunc` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
  
