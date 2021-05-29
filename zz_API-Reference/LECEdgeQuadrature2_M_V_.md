#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature.Linear](BoSSS_Foundation_Quadrature_Linear.md 'BoSSS.Foundation.Quadrature.Linear')
## LECEdgeQuadrature2&lt;M,V&gt; Class
```csharp
internal class LECEdgeQuadrature2<M,V>
    where M : ilPSP.LinSolvers.IMutableMatrix
    where V : System.Collections.Generic.IList<double>
```
#### Type parameters
<a name='BoSSS_Foundation_Quadrature_Linear_LECEdgeQuadrature2_M_V__M'></a>
`M`  
  
<a name='BoSSS_Foundation_Quadrature_Linear_LECEdgeQuadrature2_M_V__V'></a>
`V`  
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; LECEdgeQuadrature2&lt;M,V&gt;  

| Fields | |
| :--- | :--- |
| [GlobalNodes](LECEdgeQuadrature2_M_V__GlobalNodes.md 'BoSSS.Foundation.Quadrature.Linear.LECEdgeQuadrature2&lt;M,V&gt;.GlobalNodes') | Quadrature nodes in global coordinates<br /><br/>1st index: edge<br /><br/>2nd index: quadrature node<br /><br/>3rd index: spatial direction<br/> |
| [m_AffineVector](LECEdgeQuadrature2_M_V__m_AffineVector.md 'BoSSS.Foundation.Quadrature.Linear.LECEdgeQuadrature2&lt;M,V&gt;.m_AffineVector') | Affine vector where the result is saved<br/> |
| [m_alpha](LECEdgeQuadrature2_M_V__m_alpha.md 'BoSSS.Foundation.Quadrature.Linear.LECEdgeQuadrature2&lt;M,V&gt;.m_alpha') | scaling factor for accumulation<br/> |
| [m_ColL](LECEdgeQuadrature2_M_V__m_ColL.md 'BoSSS.Foundation.Quadrature.Linear.LECEdgeQuadrature2&lt;M,V&gt;.m_ColL') | length of domain basis per cell<br/> |
| [m_Matrix](LECEdgeQuadrature2_M_V__m_Matrix.md 'BoSSS.Foundation.Quadrature.Linear.LECEdgeQuadrature2&lt;M,V&gt;.m_Matrix') | Matrix where the result is saved<br/> |
| [m_ParameterFields](LECEdgeQuadrature2_M_V__m_ParameterFields.md 'BoSSS.Foundation.Quadrature.Linear.LECEdgeQuadrature2&lt;M,V&gt;.m_ParameterFields') | parameter fields<br/> |
| [m_ParameterFieldsValues_IN](LECEdgeQuadrature2_M_V__m_ParameterFieldsValues_IN.md 'BoSSS.Foundation.Quadrature.Linear.LECEdgeQuadrature2&lt;M,V&gt;.m_ParameterFieldsValues_IN') | result of parameter field evaluation, for the IN-cell<br/>index: parameter field (correlates with [m_ParameterFields](LECEdgeQuadrature2_M_V__m_ParameterFields.md 'BoSSS.Foundation.Quadrature.Linear.LECEdgeQuadrature2&lt;M,V&gt;.m_ParameterFields') |
| [m_ParameterFieldsValues_OUT](LECEdgeQuadrature2_M_V__m_ParameterFieldsValues_OUT.md 'BoSSS.Foundation.Quadrature.Linear.LECEdgeQuadrature2&lt;M,V&gt;.m_ParameterFieldsValues_OUT') | result of parameter field evaluation, for the IN-cell<br/>index: parameter field (correlates with [m_ParameterFields](LECEdgeQuadrature2_M_V__m_ParameterFields.md 'BoSSS.Foundation.Quadrature.Linear.LECEdgeQuadrature2&lt;M,V&gt;.m_ParameterFields') |
| [m_RowL](LECEdgeQuadrature2_M_V__m_RowL.md 'BoSSS.Foundation.Quadrature.Linear.LECEdgeQuadrature2&lt;M,V&gt;.m_RowL') | length of codomain basis per cell<br/> |
| [m_TestFunctions](LECEdgeQuadrature2_M_V__m_TestFunctions.md 'BoSSS.Foundation.Quadrature.Linear.LECEdgeQuadrature2&lt;M,V&gt;.m_TestFunctions') |  |
| [m_TrialFunctions](LECEdgeQuadrature2_M_V__m_TrialFunctions.md 'BoSSS.Foundation.Quadrature.Linear.LECEdgeQuadrature2&lt;M,V&gt;.m_TrialFunctions') |  |
| [NormalBuffer](LECEdgeQuadrature2_M_V__NormalBuffer.md 'BoSSS.Foundation.Quadrature.Linear.LECEdgeQuadrature2&lt;M,V&gt;.NormalBuffer') | Guess what this is!<br/> |

| Properties | |
| :--- | :--- |
| [AffineRequired](LECEdgeQuadrature2_M_V__AffineRequired.md 'BoSSS.Foundation.Quadrature.Linear.LECEdgeQuadrature2&lt;M,V&gt;.AffineRequired') | true, if integration of [m_AffineVector](LECEdgeQuadrature2_M_V__m_AffineVector.md 'BoSSS.Foundation.Quadrature.Linear.LECEdgeQuadrature2&lt;M,V&gt;.m_AffineVector') is required.<br/> |
| [DELTA](LECEdgeQuadrature2_M_V__DELTA.md 'BoSSS.Foundation.Quadrature.Linear.LECEdgeQuadrature2&lt;M,V&gt;.DELTA') | number of domain variables<br/> |
| [GAMMA](LECEdgeQuadrature2_M_V__GAMMA.md 'BoSSS.Foundation.Quadrature.Linear.LECEdgeQuadrature2&lt;M,V&gt;.GAMMA') | number of codomain variables<br/> |
| [IsNonEmpty](LECEdgeQuadrature2_M_V__IsNonEmpty.md 'BoSSS.Foundation.Quadrature.Linear.LECEdgeQuadrature2&lt;M,V&gt;.IsNonEmpty') | true, if this integrator is responsible for any component<br/> |
| [LinearRequired](LECEdgeQuadrature2_M_V__LinearRequired.md 'BoSSS.Foundation.Quadrature.Linear.LECEdgeQuadrature2&lt;M,V&gt;.LinearRequired') | true, if integration of [m_Matrix](LECEdgeQuadrature2_M_V__m_Matrix.md 'BoSSS.Foundation.Quadrature.Linear.LECEdgeQuadrature2&lt;M,V&gt;.m_Matrix') is required.<br/> |

| Methods | |
| :--- | :--- |
| [Execute(ICompositeQuadRule&lt;QuadRule&gt;, UnsetteledCoordinateMapping, IList&lt;DGField&gt;, UnsetteledCoordinateMapping, M, V, double)](LECEdgeQuadrature2_M_V__Execute_KGOo58IH1jNvhs2tTPtTYw.md 'BoSSS.Foundation.Quadrature.Linear.LECEdgeQuadrature2&lt;M,V&gt;.Execute(BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;, BoSSS.Foundation.UnsetteledCoordinateMapping, System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, BoSSS.Foundation.UnsetteledCoordinateMapping, M, V, double)') | Execution of quadrature<br/> |
