#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid')
## IComparableGrid Interface
Grid comparison, divided into two parts:  
- basic properties: [BasePropertiesComparer](IComparableGrid_BasePropertiesComparer.md 'BoSSS.Foundation.Grid.IComparableGrid.BasePropertiesComparer'), which is cheap  
- individual cells: [CellComparer](IComparableGrid_CellComparer.md 'BoSSS.Foundation.Grid.IComparableGrid.CellComparer'), expensive to run  
```csharp
public interface IComparableGrid
```

| Properties | |
| :--- | :--- |
| [BasePropertiesComparer](IComparableGrid_BasePropertiesComparer.md 'BoSSS.Foundation.Grid.IComparableGrid.BasePropertiesComparer') | Comparison of spatial dimension, cell types, number of cells, etc.<br/> |
| [CellComparer](IComparableGrid_CellComparer.md 'BoSSS.Foundation.Grid.IComparableGrid.CellComparer') | Comparison of all cells<br/> |
