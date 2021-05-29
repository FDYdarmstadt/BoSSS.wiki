#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons')
## GridCommons.Seal(GridCommons, int) Method
Usually used after [MergeLogically(GridCommons, GridCommons)](GridCommons_MergeLogically_sxx4y4NaVL4jqR1ZRSpeWA.md 'BoSSS.Foundation.Grid.Classic.GridCommons.MergeLogically(BoSSS.Foundation.Grid.Classic.GridCommons, BoSSS.Foundation.Grid.Classic.GridCommons)'); this method finds element boundaries  
which intersect geometrically, but not logically and inserts a [CellFaceTag](CellFaceTag.md 'BoSSS.Foundation.Grid.Classic.CellFaceTag') which connects those cells.  
```csharp
public static BoSSS.Foundation.Grid.Classic.GridCommons Seal(BoSSS.Foundation.Grid.Classic.GridCommons g, int upsampling=4);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridCommons_Seal(BoSSS_Foundation_Grid_Classic_GridCommons_int)_g'></a>
`g` [GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons')  
  
<a name='BoSSS_Foundation_Grid_Classic_GridCommons_Seal(BoSSS_Foundation_Grid_Classic_GridCommons_int)_upsampling'></a>
`upsampling` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons')  
