#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[Quadrature&lt;TQuadRule,TDomain&gt;](Quadrature_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;')
## Quadrature&lt;TQuadRule,TDomain&gt;.Quadrature(int[], GridData, IQuadratureScheme&lt;TQuadRule,TDomain&gt;, int, CoordinateSystem) Constructor
Alternative constructor that allows for the usage of a scheme  
instead of a compiled quadrature rule.  
```csharp
protected Quadrature(int[] noOfIntegralsPerCell, BoSSS.Foundation.Grid.Classic.GridData context, BoSSS.Foundation.Quadrature.IQuadratureScheme<TQuadRule,TDomain> scheme, int order, BoSSS.Foundation.Quadrature.CoordinateSystem cs);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__Quadrature(int___BoSSS_Foundation_Grid_Classic_GridData_BoSSS_Foundation_Quadrature_IQuadratureScheme_TQuadRule_TDomain__int_BoSSS_Foundation_Quadrature_CoordinateSystem)_noOfIntegralsPerCell'></a>
`noOfIntegralsPerCell` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__Quadrature(int___BoSSS_Foundation_Grid_Classic_GridData_BoSSS_Foundation_Quadrature_IQuadratureScheme_TQuadRule_TDomain__int_BoSSS_Foundation_Quadrature_CoordinateSystem)_context'></a>
`context` [GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData')  
  
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__Quadrature(int___BoSSS_Foundation_Grid_Classic_GridData_BoSSS_Foundation_Quadrature_IQuadratureScheme_TQuadRule_TDomain__int_BoSSS_Foundation_Quadrature_CoordinateSystem)_scheme'></a>
`scheme` [BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;](IQuadratureScheme_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;TQuadRule,TDomain&gt;')[TQuadRule](Quadrature_TQuadRule_TDomain_.md#BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__TQuadRule 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.TQuadRule')[,](IQuadratureScheme_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;TQuadRule,TDomain&gt;')[TDomain](Quadrature_TQuadRule_TDomain_.md#BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__TDomain 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.TDomain')[&gt;](IQuadratureScheme_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;TQuadRule,TDomain&gt;')  
  
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__Quadrature(int___BoSSS_Foundation_Grid_Classic_GridData_BoSSS_Foundation_Quadrature_IQuadratureScheme_TQuadRule_TDomain__int_BoSSS_Foundation_Quadrature_CoordinateSystem)_order'></a>
`order` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__Quadrature(int___BoSSS_Foundation_Grid_Classic_GridData_BoSSS_Foundation_Quadrature_IQuadratureScheme_TQuadRule_TDomain__int_BoSSS_Foundation_Quadrature_CoordinateSystem)_cs'></a>
`cs` [CoordinateSystem](CoordinateSystem.md 'BoSSS.Foundation.Quadrature.CoordinateSystem')  
integrate in physical or reference coordinates?
  
