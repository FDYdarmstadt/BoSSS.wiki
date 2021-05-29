#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.XDG](BoSSS_Foundation_XDG.md 'BoSSS.Foundation.XDG').[ILevelSet](ILevelSet.md 'BoSSS.Foundation.XDG.ILevelSet')
## ILevelSet.EvaluateHessian(int, int, NodeSet, MultidimensionalArray) Method
Evaluates all 2nd derivatives (by cell-local analytic derivation of the basis polynomials) of this field;  
this method my move to the [DGField](DGField.md 'BoSSS.Foundation.DGField')-class in future;  
```csharp
void EvaluateHessian(int j0, int Len, BoSSS.Foundation.NodeSet NS, ilPSP.MultidimensionalArray result);
```
#### Parameters
<a name='BoSSS_Foundation_XDG_ILevelSet_EvaluateHessian(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray)_j0'></a>
`j0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_XDG_ILevelSet_EvaluateHessian(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray)_Len'></a>
`Len` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_XDG_ILevelSet_EvaluateHessian(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray)_NS'></a>
`NS` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
  
<a name='BoSSS_Foundation_XDG_ILevelSet_EvaluateHessian(int_int_BoSSS_Foundation_NodeSet_ilPSP_MultidimensionalArray)_result'></a>
`result` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
<list type="bullet">
  <item>1st index: cell index <em>j</em></item>
  <item>2nd index: node index <em>m</em> into nodeset #<paramref name="NodeSetIndex" /></item>
  <item>3rd index: spatial direction of 1st derivation, <em>k</em></item>
  <item>4th index: spatial direction of 2nd derivation, <em>l</em></item>
</list>  
            So, the entry [j,m,k,l] = \f$ \frac{\partial}{\partial x_k} \frac{\partial}{\partial x_l} \varphi (\vec{\xi}_m)\f$   
            where \f$ \vec{xi}_m\f$  is the <em>m</em>-th vector in the nodeset #NodeSetIndex,  
            in the <em>j</em>-th cell.  
            
  
### Remarks
Because of 2 derivatives taken, this field needs to be at least of DG degree 2 to get a non-zero result  
from this method.  
