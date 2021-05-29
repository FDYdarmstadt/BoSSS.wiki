#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[QuadratureScheme&lt;TQuadRule,TDomain&gt;](QuadratureScheme_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;')
## QuadratureScheme&lt;TQuadRule,TDomain&gt;.GetDefaultDomain(IGridData) Method
Implement this method by returning a default domain, e.g. all cells  
or edges of the grid.  
```csharp
protected abstract TDomain GetDefaultDomain(BoSSS.Foundation.Grid.IGridData gridData);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_TQuadRule_TDomain__GetDefaultDomain(BoSSS_Foundation_Grid_IGridData)_gridData'></a>
`gridData` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
Information about the grid.  
  
#### Returns
[TDomain](QuadratureScheme_TQuadRule_TDomain_.md#BoSSS_Foundation_Quadrature_QuadratureScheme_TQuadRule_TDomain__TDomain 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.TDomain')  
A default domain of integration.  
