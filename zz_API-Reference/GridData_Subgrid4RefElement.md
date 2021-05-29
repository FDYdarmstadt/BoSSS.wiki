#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData')
## GridData.Subgrid4RefElement Property
for each cell type, the associated subgrid.  
```csharp
public System.Collections.Generic.IDictionary<BoSSS.Foundation.Grid.RefElements.RefElement,BoSSS.Foundation.Grid.SubGrid> Subgrid4RefElement { get; }
```
#### Property Value
[System.Collections.Generic.IDictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[SubGrid](SubGrid.md 'BoSSS.Foundation.Grid.SubGrid')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')
### Remarks
In contrast to [SubGrid](SubGrid.md 'BoSSS.Foundation.Grid.SubGrid')-objects, [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')-objects have almost no   
MPI-collective operations (with some exceptions).  
