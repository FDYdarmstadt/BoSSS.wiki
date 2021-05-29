#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator')
## SpatialOperator.LegacySupport_ModifyQuadSchemProvider(EdgeQuadratureScheme, CellQuadratureScheme) Method
Dirty hack in order to support legacy interfaces: modify quad scheme providers after commit  
```csharp
internal (System.Func<BoSSS.Foundation.Grid.IGridData,BoSSS.Foundation.Quadrature.EdgeQuadratureScheme>,System.Func<BoSSS.Foundation.Grid.IGridData,BoSSS.Foundation.Quadrature.CellQuadratureScheme>) LegacySupport_ModifyQuadSchemProvider(BoSSS.Foundation.Quadrature.EdgeQuadratureScheme es, BoSSS.Foundation.Quadrature.CellQuadratureScheme cs);
```
#### Parameters
<a name='BoSSS_Foundation_SpatialOperator_LegacySupport_ModifyQuadSchemProvider(BoSSS_Foundation_Quadrature_EdgeQuadratureScheme_BoSSS_Foundation_Quadrature_CellQuadratureScheme)_es'></a>
`es` [EdgeQuadratureScheme](EdgeQuadratureScheme.md 'BoSSS.Foundation.Quadrature.EdgeQuadratureScheme')  
  
<a name='BoSSS_Foundation_SpatialOperator_LegacySupport_ModifyQuadSchemProvider(BoSSS_Foundation_Quadrature_EdgeQuadratureScheme_BoSSS_Foundation_Quadrature_CellQuadratureScheme)_cs'></a>
`cs` [CellQuadratureScheme](CellQuadratureScheme.md 'BoSSS.Foundation.Quadrature.CellQuadratureScheme')  
  
#### Returns
[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[EdgeQuadratureScheme](EdgeQuadratureScheme.md 'BoSSS.Foundation.Quadrature.EdgeQuadratureScheme')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[CellQuadratureScheme](CellQuadratureScheme.md 'BoSSS.Foundation.Quadrature.CellQuadratureScheme')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')  
