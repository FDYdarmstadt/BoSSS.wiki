#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridCorrelation](GridCorrelation.md 'BoSSS.Foundation.Grid.Classic.GridCorrelation')
## GridCorrelation.MappingIndex Field
Affine transformation between old and new cells.  
- indexing: correlates with [DestGlobalId](GridCorrelation_DestGlobalId.md 'BoSSS.Foundation.Grid.Classic.GridCorrelation.DestGlobalId')  
- content: index into [GeometricMapping](GridCorrelation_GeometricMapping.md 'BoSSS.Foundation.Grid.Classic.GridCorrelation.GeometricMapping'); if negative, the mapping is the identity.  
```csharp
public int[][] MappingIndex;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
