#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[CellBoundaryQuadrature&lt;TQuadRule&gt;](CellBoundaryQuadrature_TQuadRule_.md 'BoSSS.Foundation.Quadrature.CellBoundaryQuadrature&lt;TQuadRule&gt;')
## CellBoundaryQuadrature&lt;TQuadRule&gt;.CellBoundaryQuadrature(int[], IGridData, ICompositeQuadRule&lt;TQuadRule&gt;, CoordinateSystem) Constructor
constructor, for a quadrature rule which is already compiled ([domNrule](CellBoundaryQuadrature_TQuadRule___ctor_DmBCfAapeZMVULClN3WL5A.md#BoSSS_Foundation_Quadrature_CellBoundaryQuadrature_TQuadRule__CellBoundaryQuadrature(int___BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Quadrature_ICompositeQuadRule_TQuadRule__BoSSS_Foundation_Quadrature_CoordinateSystem)_domNrule 'BoSSS.Foundation.Quadrature.CellBoundaryQuadrature&lt;TQuadRule&gt;.CellBoundaryQuadrature(int[], BoSSS.Foundation.Grid.IGridData, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;TQuadRule&gt;, BoSSS.Foundation.Quadrature.CoordinateSystem).domNrule'))  
```csharp
public CellBoundaryQuadrature(int[] noOfIntegralsPerCell, BoSSS.Foundation.Grid.IGridData context, BoSSS.Foundation.Quadrature.ICompositeQuadRule<TQuadRule> domNrule, BoSSS.Foundation.Quadrature.CoordinateSystem cs=BoSSS.Foundation.Quadrature.CoordinateSystem.Physical);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_CellBoundaryQuadrature_TQuadRule__CellBoundaryQuadrature(int___BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Quadrature_ICompositeQuadRule_TQuadRule__BoSSS_Foundation_Quadrature_CoordinateSystem)_noOfIntegralsPerCell'></a>
`noOfIntegralsPerCell` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
tensor dimension of the integrand
  
<a name='BoSSS_Foundation_Quadrature_CellBoundaryQuadrature_TQuadRule__CellBoundaryQuadrature(int___BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Quadrature_ICompositeQuadRule_TQuadRule__BoSSS_Foundation_Quadrature_CoordinateSystem)_context'></a>
`context` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
  
<a name='BoSSS_Foundation_Quadrature_CellBoundaryQuadrature_TQuadRule__CellBoundaryQuadrature(int___BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Quadrature_ICompositeQuadRule_TQuadRule__BoSSS_Foundation_Quadrature_CoordinateSystem)_domNrule'></a>
`domNrule` [BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;](ICompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;TQuadRule&gt;')[TQuadRule](CellBoundaryQuadrature_TQuadRule_.md#BoSSS_Foundation_Quadrature_CellBoundaryQuadrature_TQuadRule__TQuadRule 'BoSSS.Foundation.Quadrature.CellBoundaryQuadrature&lt;TQuadRule&gt;.TQuadRule')[&gt;](ICompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;TQuadRule&gt;')  
quadrature rule and domain
  
<a name='BoSSS_Foundation_Quadrature_CellBoundaryQuadrature_TQuadRule__CellBoundaryQuadrature(int___BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Quadrature_ICompositeQuadRule_TQuadRule__BoSSS_Foundation_Quadrature_CoordinateSystem)_cs'></a>
`cs` [CoordinateSystem](CoordinateSystem.md 'BoSSS.Foundation.Quadrature.CoordinateSystem')  
Physical or reference coordinate system?
  
