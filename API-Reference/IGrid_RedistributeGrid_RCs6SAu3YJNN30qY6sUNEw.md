#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IGrid](IGrid.md 'BoSSS.Foundation.Grid.IGrid')
## IGrid.RedistributeGrid(int[]) Method
redistributes this grid, i.e. sends cells to different processors  
```csharp
void RedistributeGrid(int[] part);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_IGrid_RedistributeGrid(int__)_part'></a>
`part` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
- index: local cell index;  
- content: MPI processor rank for respective cell;   
  
