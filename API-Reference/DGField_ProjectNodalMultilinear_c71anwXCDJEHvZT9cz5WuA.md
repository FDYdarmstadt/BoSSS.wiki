#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.ProjectNodalMultilinear(double, ScalarFunctionEx, NodeSet) Method
Similar to [ProjectNodal(double, ScalarFunctionEx, NodeSet)](DGField_ProjectNodal_4dM_NeD5j3e3JwcLoYUzcA.md 'BoSSS.Foundation.DGField.ProjectNodal(double, BoSSS.Foundation.ScalarFunctionEx, BoSSS.Foundation.NodeSet)'),  
but uses the DG coordinates associated with multi-linear basis functions  
(i.e., constant and linear term in 1D; constant, linear and  
bilinear terms in 2D; constant, linear, bilinear and trilinear  
terms in 3D)  
```csharp
public void ProjectNodalMultilinear(double alpha, BoSSS.Foundation.ScalarFunctionEx func, BoSSS.Foundation.NodeSet NodeSet);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_ProjectNodalMultilinear(double_BoSSS_Foundation_ScalarFunctionEx_BoSSS_Foundation_NodeSet)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='BoSSS_Foundation_DGField_ProjectNodalMultilinear(double_BoSSS_Foundation_ScalarFunctionEx_BoSSS_Foundation_NodeSet)_func'></a>
`func` [ScalarFunctionEx(int, int, NodeSet, MultidimensionalArray)](BoSSS_Foundation_ScalarFunctionEx_ZcBcEQndKBzyXQ2tAdzlvA.md 'BoSSS.Foundation.ScalarFunctionEx(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray)')  
  
<a name='BoSSS_Foundation_DGField_ProjectNodalMultilinear(double_BoSSS_Foundation_ScalarFunctionEx_BoSSS_Foundation_NodeSet)_NodeSet'></a>
`NodeSet` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
  
