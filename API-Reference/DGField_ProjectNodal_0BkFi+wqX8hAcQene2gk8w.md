#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.ProjectNodal(double, ScalarFunction, NodeSet) Method
Performs a nodal projection, i.e. accumulates a DG field, defined by  
\f[   
    \textrm{in each cell } K_j: \ u(\vec{\xi}_i) = \alpha f(\vec{\xi}_i) \quad \forall \vec{\xi}_i  
\f]  
to this field.  
If the number of nodes is not equal to the degrees-of-freedom in a specific cell,  
a least-square projection is performed.  
```csharp
public void ProjectNodal(double alpha, BoSSS.Foundation.ScalarFunction func, BoSSS.Foundation.NodeSet NodeSet);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_ProjectNodal(double_BoSSS_Foundation_ScalarFunction_BoSSS_Foundation_NodeSet)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
scaling of [func](DGField_ProjectNodal_0BkFi+wqX8hAcQene2gk8w.md#BoSSS_Foundation_DGField_ProjectNodal(double_BoSSS_Foundation_ScalarFunction_BoSSS_Foundation_NodeSet)_func 'BoSSS.Foundation.DGField.ProjectNodal(double, BoSSS.Foundation.ScalarFunction, BoSSS.Foundation.NodeSet).func')
  
<a name='BoSSS_Foundation_DGField_ProjectNodal(double_BoSSS_Foundation_ScalarFunction_BoSSS_Foundation_NodeSet)_func'></a>
`func` [ScalarFunction(MultidimensionalArray, MultidimensionalArray)](BoSSS_Foundation_ScalarFunction_CwYbcmsqIZaDWWsfdOXQsg.md 'BoSSS.Foundation.ScalarFunction(ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray)')  
function to be projected
  
<a name='BoSSS_Foundation_DGField_ProjectNodal(double_BoSSS_Foundation_ScalarFunction_BoSSS_Foundation_NodeSet)_NodeSet'></a>
`NodeSet` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
cell-local coordinates \f$ (\vec{xi}_1, \ldots , \vec{xi}_M) \f$  
  
