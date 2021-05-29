#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IGrid_Extensions](IGrid_Extensions.md 'BoSSS.Foundation.Grid.IGrid_Extensions')
## IGrid_Extensions.DefineEdgeTags(IGrid, Func&lt;double[],string&gt;) Method
sets values for [CellFaceTags](Cell_CellFaceTags.md 'BoSSS.Foundation.Grid.Classic.Cell.CellFaceTags') by using a  
[EdgeTagFunc](IGrid_Extensions_DefineEdgeTags_w8LgU9b2w12ixHH8eGsHGw.md#BoSSS_Foundation_Grid_IGrid_Extensions_DefineEdgeTags(BoSSS_Foundation_Grid_IGrid_System_Func_double___string_)_EdgeTagFunc 'BoSSS.Foundation.Grid.IGrid_Extensions.DefineEdgeTags(BoSSS.Foundation.Grid.IGrid, System.Func&lt;double[],string&gt;).EdgeTagFunc')-function; also adds entries with empty names  
to the [EdgeTagNames](IGridData_EdgeTagNames.md 'BoSSS.Foundation.Grid.IGridData.EdgeTagNames')-dictionary, if the edge tag  
returned by the [EdgeTagFunc](IGrid_Extensions_DefineEdgeTags_w8LgU9b2w12ixHH8eGsHGw.md#BoSSS_Foundation_Grid_IGrid_Extensions_DefineEdgeTags(BoSSS_Foundation_Grid_IGrid_System_Func_double___string_)_EdgeTagFunc 'BoSSS.Foundation.Grid.IGrid_Extensions.DefineEdgeTags(BoSSS.Foundation.Grid.IGrid, System.Func&lt;double[],string&gt;).EdgeTagFunc')-function is not in  
the dictionary  
```csharp
public static void DefineEdgeTags(this BoSSS.Foundation.Grid.IGrid g, System.Func<double[],string> EdgeTagFunc);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_IGrid_Extensions_DefineEdgeTags(BoSSS_Foundation_Grid_IGrid_System_Func_double___string_)_g'></a>
`g` [IGrid](IGrid.md 'BoSSS.Foundation.Grid.IGrid')  
  
<a name='BoSSS_Foundation_Grid_IGrid_Extensions_DefineEdgeTags(BoSSS_Foundation_Grid_IGrid_System_Func_double___string_)_EdgeTagFunc'></a>
`EdgeTagFunc` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
  
