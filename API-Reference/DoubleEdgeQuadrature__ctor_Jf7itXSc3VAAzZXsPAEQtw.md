#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[DoubleEdgeQuadrature](DoubleEdgeQuadrature.md 'BoSSS.Foundation.Quadrature.DoubleEdgeQuadrature')
## DoubleEdgeQuadrature.DoubleEdgeQuadrature(int[], GridData, ICompositeQuadRule&lt;DoubleEdgeQuadRule&gt;, CoordinateSystem) Constructor
constructor, for a quadrature rule which is already compiled ([domNrule](DoubleEdgeQuadrature__ctor_Jf7itXSc3VAAzZXsPAEQtw.md#BoSSS_Foundation_Quadrature_DoubleEdgeQuadrature_DoubleEdgeQuadrature(int___BoSSS_Foundation_Grid_Classic_GridData_BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_DoubleEdgeQuadRule__BoSSS_Foundation_Quadrature_CoordinateSystem)_domNrule 'BoSSS.Foundation.Quadrature.DoubleEdgeQuadrature.DoubleEdgeQuadrature(int[], BoSSS.Foundation.Grid.Classic.GridData, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.DoubleEdgeQuadRule&gt;, BoSSS.Foundation.Quadrature.CoordinateSystem).domNrule'))  
```csharp
public DoubleEdgeQuadrature(int[] noOfIntegralsPerCell, BoSSS.Foundation.Grid.Classic.GridData context, BoSSS.Foundation.Quadrature.ICompositeQuadRule<BoSSS.Foundation.Quadrature.DoubleEdgeQuadRule> domNrule, BoSSS.Foundation.Quadrature.CoordinateSystem cs=BoSSS.Foundation.Quadrature.CoordinateSystem.Physical);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_DoubleEdgeQuadrature_DoubleEdgeQuadrature(int___BoSSS_Foundation_Grid_Classic_GridData_BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_DoubleEdgeQuadRule__BoSSS_Foundation_Quadrature_CoordinateSystem)_noOfIntegralsPerCell'></a>
`noOfIntegralsPerCell` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
tensor dimension of the integrand
  
<a name='BoSSS_Foundation_Quadrature_DoubleEdgeQuadrature_DoubleEdgeQuadrature(int___BoSSS_Foundation_Grid_Classic_GridData_BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_DoubleEdgeQuadRule__BoSSS_Foundation_Quadrature_CoordinateSystem)_context'></a>
`context` [GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData')  
  
<a name='BoSSS_Foundation_Quadrature_DoubleEdgeQuadrature_DoubleEdgeQuadrature(int___BoSSS_Foundation_Grid_Classic_GridData_BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_DoubleEdgeQuadRule__BoSSS_Foundation_Quadrature_CoordinateSystem)_domNrule'></a>
`domNrule` [BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;](ICompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;TQuadRule&gt;')[DoubleEdgeQuadRule](DoubleEdgeQuadRule.md 'BoSSS.Foundation.Quadrature.DoubleEdgeQuadRule')[&gt;](ICompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;TQuadRule&gt;')  
quadrature rule and domain
  
<a name='BoSSS_Foundation_Quadrature_DoubleEdgeQuadrature_DoubleEdgeQuadrature(int___BoSSS_Foundation_Grid_Classic_GridData_BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_DoubleEdgeQuadRule__BoSSS_Foundation_Quadrature_CoordinateSystem)_cs'></a>
`cs` [CoordinateSystem](CoordinateSystem.md 'BoSSS.Foundation.Quadrature.CoordinateSystem')  
Physical or reference coordinate system?
  
