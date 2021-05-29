#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator')
## SpatialOperator.VolumeQuadraturSchemeProvider Property
User-customizable factory, to specify the cell/volume quadrature, see also [QuadOrderFunction](SpatialOperator_QuadOrderFunction.md 'BoSSS.Foundation.SpatialOperator.QuadOrderFunction')
```csharp
public System.Func<BoSSS.Foundation.Grid.IGridData,BoSSS.Foundation.Quadrature.CellQuadratureScheme> VolumeQuadraturSchemeProvider { get; set; }
```
#### Property Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[CellQuadratureScheme](CellQuadratureScheme.md 'BoSSS.Foundation.Quadrature.CellQuadratureScheme')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')
