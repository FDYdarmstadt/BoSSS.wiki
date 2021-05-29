#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.ProjectField(double, ScalarFunction, CellQuadratureScheme) Method
Accumulates the DG projection (with respect to [Basis](DGField_Basis.md 'BoSSS.Foundation.DGField.Basis'))  
times [alpha](DGField_ProjectField_h4uw9vsipugwiUgRt0OcJQ.md#BoSSS_Foundation_DGField_ProjectField(double_BoSSS_Foundation_ScalarFunction_BoSSS_Foundation_Quadrature_CellQuadratureScheme)_alpha 'BoSSS.Foundation.DGField.ProjectField(double, BoSSS.Foundation.ScalarFunction, BoSSS.Foundation.Quadrature.CellQuadratureScheme).alpha') to this field, i.e. <br />  
this = this + [alpha](DGField_ProjectField_h4uw9vsipugwiUgRt0OcJQ.md#BoSSS_Foundation_DGField_ProjectField(double_BoSSS_Foundation_ScalarFunction_BoSSS_Foundation_Quadrature_CellQuadratureScheme)_alpha 'BoSSS.Foundation.DGField.ProjectField(double, BoSSS.Foundation.ScalarFunction, BoSSS.Foundation.Quadrature.CellQuadratureScheme).alpha')*[func](DGField_ProjectField_h4uw9vsipugwiUgRt0OcJQ.md#BoSSS_Foundation_DGField_ProjectField(double_BoSSS_Foundation_ScalarFunction_BoSSS_Foundation_Quadrature_CellQuadratureScheme)_func 'BoSSS.Foundation.DGField.ProjectField(double, BoSSS.Foundation.ScalarFunction, BoSSS.Foundation.Quadrature.CellQuadratureScheme).func');  
```csharp
public virtual void ProjectField(double alpha, BoSSS.Foundation.ScalarFunction func, BoSSS.Foundation.Quadrature.CellQuadratureScheme scheme=null);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_ProjectField(double_BoSSS_Foundation_ScalarFunction_BoSSS_Foundation_Quadrature_CellQuadratureScheme)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
scaling of [func](DGField_ProjectField_h4uw9vsipugwiUgRt0OcJQ.md#BoSSS_Foundation_DGField_ProjectField(double_BoSSS_Foundation_ScalarFunction_BoSSS_Foundation_Quadrature_CellQuadratureScheme)_func 'BoSSS.Foundation.DGField.ProjectField(double, BoSSS.Foundation.ScalarFunction, BoSSS.Foundation.Quadrature.CellQuadratureScheme).func')
  
<a name='BoSSS_Foundation_DGField_ProjectField(double_BoSSS_Foundation_ScalarFunction_BoSSS_Foundation_Quadrature_CellQuadratureScheme)_func'></a>
`func` [ScalarFunction(MultidimensionalArray, MultidimensionalArray)](BoSSS_Foundation_ScalarFunction_CwYbcmsqIZaDWWsfdOXQsg.md 'BoSSS.Foundation.ScalarFunction(ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray)')  
  
<a name='BoSSS_Foundation_DGField_ProjectField(double_BoSSS_Foundation_ScalarFunction_BoSSS_Foundation_Quadrature_CellQuadratureScheme)_scheme'></a>
`scheme` [CellQuadratureScheme](CellQuadratureScheme.md 'BoSSS.Foundation.Quadrature.CellQuadratureScheme')  
  
