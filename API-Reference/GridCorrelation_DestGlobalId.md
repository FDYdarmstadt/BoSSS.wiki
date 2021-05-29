#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridCorrelation](GridCorrelation.md 'BoSSS.Foundation.Grid.Classic.GridCorrelation')
## GridCorrelation.DestGlobalId Field
Mapping form old cell index to GlobalId of new cells.  
- 1st index: local cell index into old grid  
- 2nd index: enumeration; for cells which are refined, this maps to the subdivisions; for coarsened cells, or cells which are not changed, the enumeration contains only one element.  
- content: GlobalId of destination cell  
```csharp
public long[][] DestGlobalId;
```
#### Field Value
[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
