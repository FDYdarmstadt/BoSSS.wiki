#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.ProjectNodal(double, ScalarFunctionEx, NodeSet) Method
Performs a nodal projection, i.e. accumulates a DG field, defined by  
\f[   
    \textrm{in each cell } K_j: \ u(\vec{\xi}_i) = \alpha f(\vec{\xi}_i) \quad \forall \vec{\xi}_i  
\f]  
to this field. If the number of nodes is not equal to the  
degrees-of-freedom in a specific cell, a least-square projection is  
performed.  
```csharp
public void ProjectNodal(double alpha, BoSSS.Foundation.ScalarFunctionEx func, BoSSS.Foundation.NodeSet NodeSet);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_ProjectNodal(double_BoSSS_Foundation_ScalarFunctionEx_BoSSS_Foundation_NodeSet)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
scaling of [func](DGField_ProjectNodal_4dM_NeD5j3e3JwcLoYUzcA.md#BoSSS_Foundation_DGField_ProjectNodal(double_BoSSS_Foundation_ScalarFunctionEx_BoSSS_Foundation_NodeSet)_func 'BoSSS.Foundation.DGField.ProjectNodal(double, BoSSS.Foundation.ScalarFunctionEx, BoSSS.Foundation.NodeSet).func')
  
<a name='BoSSS_Foundation_DGField_ProjectNodal(double_BoSSS_Foundation_ScalarFunctionEx_BoSSS_Foundation_NodeSet)_func'></a>
`func` [ScalarFunctionEx(int, int, NodeSet, MultidimensionalArray)](BoSSS_Foundation_ScalarFunctionEx_ZcBcEQndKBzyXQ2tAdzlvA.md 'BoSSS.Foundation.ScalarFunctionEx(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray)')  
function to be projected
  
<a name='BoSSS_Foundation_DGField_ProjectNodal(double_BoSSS_Foundation_ScalarFunctionEx_BoSSS_Foundation_NodeSet)_NodeSet'></a>
`NodeSet` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
cell-local coordinates \f$ (\vec{xi}_1, \ldots , \vec{xi}_M) \f$  
  
