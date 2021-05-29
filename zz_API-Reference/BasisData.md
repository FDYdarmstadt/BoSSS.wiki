#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid')
## BasisData Class
Common, heavy-weighted data (e.g. evaluation caches, orthonormalization trafo, etc.) for all [Basis](Basis.md 'BoSSS.Foundation.Basis')-objects.  
```csharp
public abstract class BasisData
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; BasisData  

Derived  
&#8627; [_BasisData](AggregationGridData__BasisData.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData._BasisData')  
&#8627; [_BasisData](GridData__BasisData.md 'BoSSS.Foundation.Grid.Classic.GridData._BasisData')  

| Constructors | |
| :--- | :--- |
| [BasisData(IGridData)](BasisData__ctor_9PUCVgZhOqjOJroq2oDJMw.md 'BoSSS.Foundation.Grid.BasisData.BasisData(BoSSS.Foundation.Grid.IGridData)') | ctor<br/> |

| Fields | |
| :--- | :--- |
| [m_Owner](BasisData_m_Owner.md 'BoSSS.Foundation.Grid.BasisData.m_Owner') | reference to owner object<br/> |

| Properties | |
| :--- | :--- |
| [BasisGradientValues](BasisData_BasisGradientValues.md 'BoSSS.Foundation.Grid.BasisData.BasisGradientValues') | Cached evaluation of basis polynomials gradients \f$ \nabla_{\vec{xi}} \phi_n \f$ in reference space.<br/> |
| [BasisHessianValues](BasisData_BasisHessianValues.md 'BoSSS.Foundation.Grid.BasisData.BasisHessianValues') | Cached evaluation of basis polynomials Hessian \f$ \partial_{\vec{xi}}^2 \phi_n \f$ in reference space.<br/> |
| [BasisValues](BasisData_BasisValues.md 'BoSSS.Foundation.Grid.BasisData.BasisValues') | Cached evaluation of basis polynomials \f$ \phi_n \f$ in reference space.<br/> |
| [CellBasisGradientValues](BasisData_CellBasisGradientValues.md 'BoSSS.Foundation.Grid.BasisData.CellBasisGradientValues') | Values of polynomials gradients in cells, \f$ \nabla_{\vec{x}} \phi_{j n} \f$<br/> |
| [CellBasisHessianValues](BasisData_CellBasisHessianValues.md 'BoSSS.Foundation.Grid.BasisData.CellBasisHessianValues') | Values of polynomials gradients in cells, \f$ \partial^2_{\vec{x}} \phi_{j n} \f$<br/> |
| [CellBasisValues](BasisData_CellBasisValues.md 'BoSSS.Foundation.Grid.BasisData.CellBasisValues') | Values of polynomials in cells,  \f$ \phi_{j n} \f$<br/> |
| [EdgeEval](BasisData_EdgeEval.md 'BoSSS.Foundation.Grid.BasisData.EdgeEval') | Evaluation of the reference basis values \f$ \phi_n \f$ for edges.<br/> |
| [EdgeGradientEval](BasisData_EdgeGradientEval.md 'BoSSS.Foundation.Grid.BasisData.EdgeGradientEval') | Evaluation of the reference basis gradient values \f$ \nabla_{\vec{xi}} \phi_n \f$ for edges.<br/> |
| [OrthonormalizationTrafo](BasisData_OrthonormalizationTrafo.md 'BoSSS.Foundation.Grid.BasisData.OrthonormalizationTrafo') | Change of basis to provide orthonormality in physical coordinates.<br/>The orthonormalization transformation depends on cell and polynomial degree of the basis,<br/>but is independent from the used node set.<br/> |
| [Scaling](BasisData_Scaling.md 'BoSSS.Foundation.Grid.BasisData.Scaling') | For a cell , with an affine-linear<br/>transformation to the reference cell, the basis polynomials are<br/>scaled by the factor [Scaling](BasisData_Scaling.md 'BoSSS.Foundation.Grid.BasisData.Scaling')[]<br/>in order to preserve orthonormality under the transformation.<br/> |

| Methods | |
| :--- | :--- |
| [Compute_OrthonormalizationTrafo(int, int, int)](BasisData_Compute_OrthonormalizationTrafo_Nf1aN9LKNSULp3m4F65S0w.md 'BoSSS.Foundation.Grid.BasisData.Compute_OrthonormalizationTrafo(int, int, int)') | Returns the required orthonormalization transformation (for reference to physical elements) for each cell<br/> |
| [EvaluateBasis(NodeSet, int)](BasisData_EvaluateBasis_Ntu82P+Ci_aeCBxxMKLrTQ.md 'BoSSS.Foundation.Grid.BasisData.EvaluateBasis(BoSSS.Foundation.NodeSet, int)') | Used by the [BasisValues](BasisData_BasisValues.md 'BoSSS.Foundation.Grid.BasisData.BasisValues')-cache.<br/> |
| [EvaluateBasisGradient(NodeSet, int)](BasisData_EvaluateBasisGradient_pDnB8Qehe2rCe2bsv+GgYg.md 'BoSSS.Foundation.Grid.BasisData.EvaluateBasisGradient(BoSSS.Foundation.NodeSet, int)') | Used by the [BasisGradientValues](BasisData_BasisGradientValues.md 'BoSSS.Foundation.Grid.BasisData.BasisGradientValues')-cache.<br/> |
| [EvaluateBasisHessian(NodeSet, int)](BasisData_EvaluateBasisHessian_LpTxE9b2Na_BdqIRdQqbkg.md 'BoSSS.Foundation.Grid.BasisData.EvaluateBasisHessian(BoSSS.Foundation.NodeSet, int)') | Used by the [BasisHessianValues](BasisData_BasisHessianValues.md 'BoSSS.Foundation.Grid.BasisData.BasisHessianValues')-cache.<br/> |
| [GetNdim(int, int, int, NodeSet)](BasisData_GetNdim_2RRwGfIpqyJ3TkhZFsj2Fg.md 'BoSSS.Foundation.Grid.BasisData.GetNdim(int, int, int, BoSSS.Foundation.NodeSet)') | Number of degrees-of-freedom for polynomial degree [Degree](BasisData_GetNdim_2RRwGfIpqyJ3TkhZFsj2Fg.md#BoSSS_Foundation_Grid_BasisData_GetNdim(int_int_int_BoSSS_Foundation_NodeSet)_Degree 'BoSSS.Foundation.Grid.BasisData.GetNdim(int, int, int, BoSSS.Foundation.NodeSet).Degree').<br/> |
| [GetOrthonormalPolynomials(int)](BasisData_GetOrthonormalPolynomials_WafbiXb8Ul3khC1dEsKmzg.md 'BoSSS.Foundation.Grid.BasisData.GetOrthonormalPolynomials(int)') | Returns the orthonormal approximation polynomials \f$ \phi_n \f$ up to a specific degree.<br/> |
| [GetOrthonormalPolynomials1stDeriv(int)](BasisData_GetOrthonormalPolynomials1stDeriv_fmEEts6qZZMivIoL4b0yJw.md 'BoSSS.Foundation.Grid.BasisData.GetOrthonormalPolynomials1stDeriv(int)') | Returns the 1st derivatives of the orthonormal approximation polynomials, <br/>i.e. \f$ \nabla_{\vec{\xi}} \phi_n \f$ up to a specific degree.<br/> |
| [GetOrthonormalPolynomials2ndDeriv(int)](BasisData_GetOrthonormalPolynomials2ndDeriv_WLiWFoVAi3T89qX9ddqEsQ.md 'BoSSS.Foundation.Grid.BasisData.GetOrthonormalPolynomials2ndDeriv(int)') | Returns the 2nd derivatives of the orthonormal approximation polynomials, <br/>i.e. \f$ \nabla_{\vec{\xi}} \phi_n \f$ up to a specific degree.<br/> |
