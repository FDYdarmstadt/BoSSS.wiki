#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.ProjectField(double, ScalarFunctionEx, CellQuadratureScheme) Method
Accumulates the DG projection (with respect to [Basis](DGField_Basis.md 'BoSSS.Foundation.DGField.Basis'))  
times [alpha](DGField_ProjectField_aUmuVLMLNwS1VEO77Hr_7Q.md#BoSSS_Foundation_DGField_ProjectField(double_BoSSS_Foundation_ScalarFunctionEx_BoSSS_Foundation_Quadrature_CellQuadratureScheme)_alpha 'BoSSS.Foundation.DGField.ProjectField(double, BoSSS.Foundation.ScalarFunctionEx, BoSSS.Foundation.Quadrature.CellQuadratureScheme).alpha') to this field, i.e. <br />  
this = this + [alpha](DGField_ProjectField_aUmuVLMLNwS1VEO77Hr_7Q.md#BoSSS_Foundation_DGField_ProjectField(double_BoSSS_Foundation_ScalarFunctionEx_BoSSS_Foundation_Quadrature_CellQuadratureScheme)_alpha 'BoSSS.Foundation.DGField.ProjectField(double, BoSSS.Foundation.ScalarFunctionEx, BoSSS.Foundation.Quadrature.CellQuadratureScheme).alpha')*[func](DGField_ProjectField_aUmuVLMLNwS1VEO77Hr_7Q.md#BoSSS_Foundation_DGField_ProjectField(double_BoSSS_Foundation_ScalarFunctionEx_BoSSS_Foundation_Quadrature_CellQuadratureScheme)_func 'BoSSS.Foundation.DGField.ProjectField(double, BoSSS.Foundation.ScalarFunctionEx, BoSSS.Foundation.Quadrature.CellQuadratureScheme).func');  
```csharp
public void ProjectField(double alpha, BoSSS.Foundation.ScalarFunctionEx func, BoSSS.Foundation.Quadrature.CellQuadratureScheme scheme=null);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_ProjectField(double_BoSSS_Foundation_ScalarFunctionEx_BoSSS_Foundation_Quadrature_CellQuadratureScheme)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
scaling of [func](DGField_ProjectField_aUmuVLMLNwS1VEO77Hr_7Q.md#BoSSS_Foundation_DGField_ProjectField(double_BoSSS_Foundation_ScalarFunctionEx_BoSSS_Foundation_Quadrature_CellQuadratureScheme)_func 'BoSSS.Foundation.DGField.ProjectField(double, BoSSS.Foundation.ScalarFunctionEx, BoSSS.Foundation.Quadrature.CellQuadratureScheme).func')
  
<a name='BoSSS_Foundation_DGField_ProjectField(double_BoSSS_Foundation_ScalarFunctionEx_BoSSS_Foundation_Quadrature_CellQuadratureScheme)_func'></a>
`func` [ScalarFunctionEx(int, int, NodeSet, MultidimensionalArray)](BoSSS_Foundation_ScalarFunctionEx_ZcBcEQndKBzyXQ2tAdzlvA.md 'BoSSS.Foundation.ScalarFunctionEx(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray)')  
  
<a name='BoSSS_Foundation_DGField_ProjectField(double_BoSSS_Foundation_ScalarFunctionEx_BoSSS_Foundation_Quadrature_CellQuadratureScheme)_scheme'></a>
`scheme` [CellQuadratureScheme](CellQuadratureScheme.md 'BoSSS.Foundation.Quadrature.CellQuadratureScheme')  
  
