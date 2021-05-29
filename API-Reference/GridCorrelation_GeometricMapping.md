#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridCorrelation](GridCorrelation.md 'BoSSS.Foundation.Grid.Classic.GridCorrelation')
## GridCorrelation.GeometricMapping Field
Affine transformation from cell-local coordinate system to cell-local coordinate system.  
- 1st index: cell reference element, correlates with [RefElements](GridCommons_RefElements.md 'BoSSS.Foundation.Grid.Classic.GridCommons.RefElements')  
- 2nd index: refinement leaf index  
```csharp
public AffineTrafo[][] GeometricMapping;
```
#### Field Value
[BoSSS.Platform.LinAlg.AffineTrafo](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Platform.LinAlg.AffineTrafo 'BoSSS.Platform.LinAlg.AffineTrafo')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
