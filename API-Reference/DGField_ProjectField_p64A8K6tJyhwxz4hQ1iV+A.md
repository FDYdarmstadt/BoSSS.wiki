#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.ProjectField(double, ScalarFunction, ICompositeQuadRule&lt;QuadRule&gt;) Method
Accumulates the DG projection (with respect to [Basis](DGField_Basis.md 'BoSSS.Foundation.DGField.Basis'))  
times [alpha](DGField_ProjectField_p64A8K6tJyhwxz4hQ1iV+A.md#BoSSS_Foundation_DGField_ProjectField(double_BoSSS_Foundation_ScalarFunction_BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule_)_alpha 'BoSSS.Foundation.DGField.ProjectField(double, BoSSS.Foundation.ScalarFunction, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;).alpha') to this field, i.e. <br />  
this = this + [alpha](DGField_ProjectField_p64A8K6tJyhwxz4hQ1iV+A.md#BoSSS_Foundation_DGField_ProjectField(double_BoSSS_Foundation_ScalarFunction_BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule_)_alpha 'BoSSS.Foundation.DGField.ProjectField(double, BoSSS.Foundation.ScalarFunction, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;).alpha')*[func](DGField_ProjectField_p64A8K6tJyhwxz4hQ1iV+A.md#BoSSS_Foundation_DGField_ProjectField(double_BoSSS_Foundation_ScalarFunction_BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule_)_func 'BoSSS.Foundation.DGField.ProjectField(double, BoSSS.Foundation.ScalarFunction, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;).func');  
```csharp
public virtual void ProjectField(double alpha, BoSSS.Foundation.ScalarFunction func, BoSSS.Foundation.Quadrature.ICompositeQuadRule<BoSSS.Foundation.Quadrature.QuadRule> rule);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_ProjectField(double_BoSSS_Foundation_ScalarFunction_BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule_)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
scaling of [func](DGField_ProjectField_p64A8K6tJyhwxz4hQ1iV+A.md#BoSSS_Foundation_DGField_ProjectField(double_BoSSS_Foundation_ScalarFunction_BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule_)_func 'BoSSS.Foundation.DGField.ProjectField(double, BoSSS.Foundation.ScalarFunction, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;).func')
  
<a name='BoSSS_Foundation_DGField_ProjectField(double_BoSSS_Foundation_ScalarFunction_BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule_)_func'></a>
`func` [ScalarFunction(MultidimensionalArray, MultidimensionalArray)](BoSSS_Foundation_ScalarFunction_CwYbcmsqIZaDWWsfdOXQsg.md 'BoSSS.Foundation.ScalarFunction(ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray)')  
  
<a name='BoSSS_Foundation_DGField_ProjectField(double_BoSSS_Foundation_ScalarFunction_BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule_)_rule'></a>
`rule` [BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;](ICompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;TQuadRule&gt;')[QuadRule](QuadRule.md 'BoSSS.Foundation.Quadrature.QuadRule')[&gt;](ICompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;TQuadRule&gt;')  
quadrature rule  
  
