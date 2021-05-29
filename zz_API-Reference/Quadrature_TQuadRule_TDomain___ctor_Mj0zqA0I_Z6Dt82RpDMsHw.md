#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[Quadrature&lt;TQuadRule,TDomain&gt;](Quadrature_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;')
## Quadrature&lt;TQuadRule,TDomain&gt;.Quadrature(int[], IGridData, ICompositeQuadRule&lt;TQuadRule&gt;, CoordinateSystem) Constructor
Standard constructor  
```csharp
protected Quadrature(int[] noOfIntegralsPerCell, BoSSS.Foundation.Grid.IGridData context, BoSSS.Foundation.Quadrature.ICompositeQuadRule<TQuadRule> rule, BoSSS.Foundation.Quadrature.CoordinateSystem cs);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__Quadrature(int___BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Quadrature_ICompositeQuadRule_TQuadRule__BoSSS_Foundation_Quadrature_CoordinateSystem)_noOfIntegralsPerCell'></a>
`noOfIntegralsPerCell` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The number of integrals to be computed  
  
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__Quadrature(int___BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Quadrature_ICompositeQuadRule_TQuadRule__BoSSS_Foundation_Quadrature_CoordinateSystem)_context'></a>
`context` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
see [gridData](Quadrature_TQuadRule_TDomain__gridData.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.gridData').  
  
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__Quadrature(int___BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Quadrature_ICompositeQuadRule_TQuadRule__BoSSS_Foundation_Quadrature_CoordinateSystem)_rule'></a>
`rule` [BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;](ICompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;TQuadRule&gt;')[TQuadRule](Quadrature_TQuadRule_TDomain_.md#BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__TQuadRule 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.TQuadRule')[&gt;](ICompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;TQuadRule&gt;')  
quadrature domain and rules.  
  
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__Quadrature(int___BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Quadrature_ICompositeQuadRule_TQuadRule__BoSSS_Foundation_Quadrature_CoordinateSystem)_cs'></a>
`cs` [CoordinateSystem](CoordinateSystem.md 'BoSSS.Foundation.Quadrature.CoordinateSystem')  
integrate in physical or reference coordinates?
  
