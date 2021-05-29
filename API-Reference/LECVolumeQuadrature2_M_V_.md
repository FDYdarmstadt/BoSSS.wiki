#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature.Linear](BoSSS_Foundation_Quadrature_Linear.md 'BoSSS.Foundation.Quadrature.Linear')
## LECVolumeQuadrature2&lt;M,V&gt; Class
```csharp
internal class LECVolumeQuadrature2<M,V>
    where M : ilPSP.LinSolvers.IMutableMatrix
    where V : System.Collections.Generic.IList<double>
```
#### Type parameters
<a name='BoSSS_Foundation_Quadrature_Linear_LECVolumeQuadrature2_M_V__M'></a>
`M`  
  
<a name='BoSSS_Foundation_Quadrature_Linear_LECVolumeQuadrature2_M_V__V'></a>
`V`  
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; LECVolumeQuadrature2&lt;M,V&gt;  

| Fields | |
| :--- | :--- |
| [m_alpha](LECVolumeQuadrature2_M_V__m_alpha.md 'BoSSS.Foundation.Quadrature.Linear.LECVolumeQuadrature2&lt;M,V&gt;.m_alpha') | scaling factor for accumulation<br/> |
| [m_ColL](LECVolumeQuadrature2_M_V__m_ColL.md 'BoSSS.Foundation.Quadrature.Linear.LECVolumeQuadrature2&lt;M,V&gt;.m_ColL') | length of domain basis per cell<br/> |
| [m_Matrix](LECVolumeQuadrature2_M_V__m_Matrix.md 'BoSSS.Foundation.Quadrature.Linear.LECVolumeQuadrature2&lt;M,V&gt;.m_Matrix') | Matrix where the linear part of the operator is saved.<br/> |
| [m_ParameterFields](LECVolumeQuadrature2_M_V__m_ParameterFields.md 'BoSSS.Foundation.Quadrature.Linear.LECVolumeQuadrature2&lt;M,V&gt;.m_ParameterFields') | parameter fields<br/> |
| [m_RowL](LECVolumeQuadrature2_M_V__m_RowL.md 'BoSSS.Foundation.Quadrature.Linear.LECVolumeQuadrature2&lt;M,V&gt;.m_RowL') | length of codomain basis per cell<br/> |
| [m_Ufunctions](LECVolumeQuadrature2_M_V__m_Ufunctions.md 'BoSSS.Foundation.Quadrature.Linear.LECVolumeQuadrature2&lt;M,V&gt;.m_Ufunctions') |  |
| [m_Vector](LECVolumeQuadrature2_M_V__m_Vector.md 'BoSSS.Foundation.Quadrature.Linear.LECVolumeQuadrature2&lt;M,V&gt;.m_Vector') | Vector where the affine part of the operator is saved.<br/> |
| [m_Vfunctions](LECVolumeQuadrature2_M_V__m_Vfunctions.md 'BoSSS.Foundation.Quadrature.Linear.LECVolumeQuadrature2&lt;M,V&gt;.m_Vfunctions') |  |
| [m_VolumeForm_GradUxGradV](LECVolumeQuadrature2_M_V__m_VolumeForm_GradUxGradV.md 'BoSSS.Foundation.Quadrature.Linear.LECVolumeQuadrature2&lt;M,V&gt;.m_VolumeForm_GradUxGradV') | index: test function/codomain variable<br/> |
| [m_VolumeForm_GradUxV](LECVolumeQuadrature2_M_V__m_VolumeForm_GradUxV.md 'BoSSS.Foundation.Quadrature.Linear.LECVolumeQuadrature2&lt;M,V&gt;.m_VolumeForm_GradUxV') | index: test function/codomain variable<br/> |
| [m_VolumeForm_UxGradV](LECVolumeQuadrature2_M_V__m_VolumeForm_UxGradV.md 'BoSSS.Foundation.Quadrature.Linear.LECVolumeQuadrature2&lt;M,V&gt;.m_VolumeForm_UxGradV') | index: test function/codomain variable<br/> |
| [m_VolumeForm_UxV](LECVolumeQuadrature2_M_V__m_VolumeForm_UxV.md 'BoSSS.Foundation.Quadrature.Linear.LECVolumeQuadrature2&lt;M,V&gt;.m_VolumeForm_UxV') | index: test function/codomain variable<br/> |
| [m_VolumeSource_GradV](LECVolumeQuadrature2_M_V__m_VolumeSource_GradV.md 'BoSSS.Foundation.Quadrature.Linear.LECVolumeQuadrature2&lt;M,V&gt;.m_VolumeSource_GradV') | index: test function/codomain variable<br/> |
| [m_VolumeSource_V](LECVolumeQuadrature2_M_V__m_VolumeSource_V.md 'BoSSS.Foundation.Quadrature.Linear.LECVolumeQuadrature2&lt;M,V&gt;.m_VolumeSource_V') | index: test function/codomain variable<br/> |

| Properties | |
| :--- | :--- |
| [AffineRequired](LECVolumeQuadrature2_M_V__AffineRequired.md 'BoSSS.Foundation.Quadrature.Linear.LECVolumeQuadrature2&lt;M,V&gt;.AffineRequired') | true, if integration of [m_Vector](LECVolumeQuadrature2_M_V__m_Vector.md 'BoSSS.Foundation.Quadrature.Linear.LECVolumeQuadrature2&lt;M,V&gt;.m_Vector') is required.<br/> |
| [DELTA](LECVolumeQuadrature2_M_V__DELTA.md 'BoSSS.Foundation.Quadrature.Linear.LECVolumeQuadrature2&lt;M,V&gt;.DELTA') | number of domain variables<br/> |
| [GAMMA](LECVolumeQuadrature2_M_V__GAMMA.md 'BoSSS.Foundation.Quadrature.Linear.LECVolumeQuadrature2&lt;M,V&gt;.GAMMA') | number of codomain variables<br/> |
| [IsNonEmpty](LECVolumeQuadrature2_M_V__IsNonEmpty.md 'BoSSS.Foundation.Quadrature.Linear.LECVolumeQuadrature2&lt;M,V&gt;.IsNonEmpty') | true, if this integrator is responsible for any component<br/> |
| [LinearRequired](LECVolumeQuadrature2_M_V__LinearRequired.md 'BoSSS.Foundation.Quadrature.Linear.LECVolumeQuadrature2&lt;M,V&gt;.LinearRequired') | true, if integration of [m_Matrix](LECVolumeQuadrature2_M_V__m_Matrix.md 'BoSSS.Foundation.Quadrature.Linear.LECVolumeQuadrature2&lt;M,V&gt;.m_Matrix') is required.<br/> |

| Methods | |
| :--- | :--- |
| [Execute(ICompositeQuadRule&lt;QuadRule&gt;, UnsetteledCoordinateMapping, IList&lt;DGField&gt;, UnsetteledCoordinateMapping, M, V, double)](LECVolumeQuadrature2_M_V__Execute_t4pnwfm8chQnZOCj0_kV8g.md 'BoSSS.Foundation.Quadrature.Linear.LECVolumeQuadrature2&lt;M,V&gt;.Execute(BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;, BoSSS.Foundation.UnsetteledCoordinateMapping, System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, BoSSS.Foundation.UnsetteledCoordinateMapping, M, V, double)') | Performs the integration of edge components.<br/> |
