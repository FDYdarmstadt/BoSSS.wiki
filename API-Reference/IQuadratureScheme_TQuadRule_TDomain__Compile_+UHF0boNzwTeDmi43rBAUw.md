#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[IQuadratureScheme&lt;TQuadRule,TDomain&gt;](IQuadratureScheme_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;TQuadRule,TDomain&gt;')
## IQuadratureScheme&lt;TQuadRule,TDomain&gt;.Compile(IGridData, int) Method
Compiles the chain of factories (see [FactoryChain](IQuadratureScheme_TQuadRule_TDomain__FactoryChain.md 'BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;TQuadRule,TDomain&gt;.FactoryChain'))  
into a composite quadrature rules, i.e. a fixed mapping of chunks  
and quadrature rules.  
```csharp
BoSSS.Foundation.Quadrature.ICompositeQuadRule<TQuadRule> Compile(BoSSS.Foundation.Grid.IGridData gridData, int order);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_IQuadratureScheme_TQuadRule_TDomain__Compile(BoSSS_Foundation_Grid_IGridData_int)_gridData'></a>
`gridData` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
Information about the grid.  
  
<a name='BoSSS_Foundation_Quadrature_IQuadratureScheme_TQuadRule_TDomain__Compile(BoSSS_Foundation_Grid_IGridData_int)_order'></a>
`order` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The minimum desired order of accuracy (if applicable)  
  
#### Returns
[BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;](ICompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;TQuadRule&gt;')[TQuadRule](IQuadratureScheme_TQuadRule_TDomain_.md#BoSSS_Foundation_Quadrature_IQuadratureScheme_TQuadRule_TDomain__TQuadRule 'BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;TQuadRule,TDomain&gt;.TQuadRule')[&gt;](ICompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;TQuadRule&gt;')  
A quadrature  
