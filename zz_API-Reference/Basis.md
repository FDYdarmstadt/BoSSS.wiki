#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## Basis Class
An orthonormal, modal basis \f$ \phi_{j,n} \f$ for a DG approximation of absolute degree [Degree](Basis_Degree.md 'BoSSS.Foundation.Basis.Degree').  
```csharp
public class Basis
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Basis  

| Constructors | |
| :--- | :--- |
| [Basis(IGridData, int)](Basis__ctor_7m1dyzeer3V0mmDHuhEUMA.md 'BoSSS.Foundation.Basis.Basis(BoSSS.Foundation.Grid.IGridData, int)') | creates a new basis<br/> |

| Fields | |
| :--- | :--- |
| [m_GridDat](Basis_m_GridDat.md 'BoSSS.Foundation.Basis.m_GridDat') | See [GridDat](Basis_GridDat.md 'BoSSS.Foundation.Basis.GridDat') |
| [m_Initializer](Basis_m_Initializer.md 'BoSSS.Foundation.Basis.m_Initializer') | See [Initializer](Basis_Initializer.md 'BoSSS.Foundation.Basis.Initializer') |

| Properties | |
| :--- | :--- |
| [Data](Basis_Data.md 'BoSSS.Foundation.Basis.Data') | common basis<br/> |
| [Degree](Basis_Degree.md 'BoSSS.Foundation.Basis.Degree') | highest polynomial degree of all basis polynomials<br/> |
| [GridDat](Basis_GridDat.md 'BoSSS.Foundation.Basis.GridDat') | reference to grid of this basis<br/> |
| [Initializer](Basis_Initializer.md 'BoSSS.Foundation.Basis.Initializer') | To support IO-architecture, NOT for direct user interaction. Note<br/>that it is essential that this member always returns the SAME<br/>object (reference-equals)!<br/> |
| [IsOrthonormal](Basis_IsOrthonormal.md 'BoSSS.Foundation.Basis.IsOrthonormal') | True if the basis forms an orthonormal system; otherwise false. Eh' klar...<br/> |
| [Length](Basis_Length.md 'BoSSS.Foundation.Basis.Length') | if [MinimalLength](Basis_MinimalLength.md 'BoSSS.Foundation.Basis.MinimalLength')==[MaximalLength](Basis_MaximalLength.md 'BoSSS.Foundation.Basis.MaximalLength'),<br/>this value; otherwise an exception.<br/> |
| [MaximalLength](Basis_MaximalLength.md 'BoSSS.Foundation.Basis.MaximalLength') | the maximum number of basis polynomials (per cell) over all cells;<br/> |
| [MinimalLength](Basis_MinimalLength.md 'BoSSS.Foundation.Basis.MinimalLength') | the minimal number of basis polynomials (per cell) over all cells;<br/> |
| [Polynomials](Basis_Polynomials.md 'BoSSS.Foundation.Basis.Polynomials') | the DG basis functions for the reference elements<br/> |

| Methods | |
| :--- | :--- |
| [CellEval(NodeSet, int, int)](Basis_CellEval__OYh45mQSqUxKgT70OSuag.md 'BoSSS.Foundation.Basis.CellEval(BoSSS.Foundation.NodeSet, int, int)') | Evaluates all polynomials in this basis (see [Polynomials](Basis_Polynomials.md 'BoSSS.Foundation.Basis.Polynomials')) within specified cells.<br/> |
| [CellEval2ndDeriv(NodeSet, int, int)](Basis_CellEval2ndDeriv_bm9oYRIn14Da6wGhIRj01w.md 'BoSSS.Foundation.Basis.CellEval2ndDeriv(BoSSS.Foundation.NodeSet, int, int)') | A vectorized evaluation for the 2nd derivative, i.e. the Hessian, in physical coordinates: \f$ \partial^2_{\vec{x}} \phi_{j n} \f$.<br/> |
| [CellEvalGradient(NodeSet, int, int)](Basis_CellEvalGradient_XBEmXMwoqyavf0hudcKUlA.md 'BoSSS.Foundation.Basis.CellEvalGradient(BoSSS.Foundation.NodeSet, int, int)') | Evaluates the gradient of all polynomials in this basis (see [Polynomials](Basis_Polynomials.md 'BoSSS.Foundation.Basis.Polynomials')) within specified cells.<br/> |
| [EdgeEval(NodeSet, int, int)](Basis_EdgeEval_AwWPBrs4qoG2LA5gGpBxxQ.md 'BoSSS.Foundation.Basis.EdgeEval(BoSSS.Foundation.NodeSet, int, int)') | Evaluates all polynomials in this basis (see [Polynomials](Basis_Polynomials.md 'BoSSS.Foundation.Basis.Polynomials')) at specified edges.<br/> |
| [EdgeEvalGradient(NodeSet, int, int)](Basis_EdgeEvalGradient_xBYLtOa0oKdu8WjXgF5F6g.md 'BoSSS.Foundation.Basis.EdgeEvalGradient(BoSSS.Foundation.NodeSet, int, int)') | Evaluates the gradient of all polynomials in this basis (see [Polynomials](Basis_Polynomials.md 'BoSSS.Foundation.Basis.Polynomials')) at specified edges.<br/> |
| [Equals(object)](Basis_Equals_lKDmguJgZZLXHd0oDlPzhQ.md 'BoSSS.Foundation.Basis.Equals(object)') | two [Basis](Basis.md 'BoSSS.Foundation.Basis')-objects are equal, if their polynomial list<br/>([Polynomials](Basis_Polynomials.md 'BoSSS.Foundation.Basis.Polynomials')) is equal (equal Guid for each entry).<br/> |
| [Evaluate(NodeSet)](Basis_Evaluate_ARS9Ggugra8oBM0zi6ALWg.md 'BoSSS.Foundation.Basis.Evaluate(BoSSS.Foundation.NodeSet)') | Evaluates all polynomials in reference space<br/>in this basis (see [Polynomials](Basis_Polynomials.md 'BoSSS.Foundation.Basis.Polynomials'));<br/> |
| [Evaluate2ndDeriv(NodeSet)](Basis_Evaluate2ndDeriv_jR5ZAOvM1jCQ_DNXFVP4mg.md 'BoSSS.Foundation.Basis.Evaluate2ndDeriv(BoSSS.Foundation.NodeSet)') | A vectorized evaluation for the 2nd derivative, i.e. the Hessian, in reference coordinates: \f$ \partial^2_{\vec{\xi}} \phi_n \f$.<br/> |
| [EvaluateGradient(NodeSet)](Basis_EvaluateGradient_0cnHwlbdVCK2xbXkDuu1wg.md 'BoSSS.Foundation.Basis.EvaluateGradient(BoSSS.Foundation.NodeSet)') | Evaluates the gradient of all polynomials in reference space in this basis (see [Polynomials](Basis_Polynomials.md 'BoSSS.Foundation.Basis.Polynomials'));<br/> |
| [GetChangeofBasisMatrix(int, PolynomialList)](Basis_GetChangeofBasisMatrix_n9SJ5fdI1rODlaYAPeRWJA.md 'BoSSS.Foundation.Basis.GetChangeofBasisMatrix(int, BoSSS.Foundation.Grid.PolynomialList)') | Change-of-basis, in cell 0 <br/> |
| [GetExtrapolationMatrices(int[,], MultidimensionalArray, MultidimensionalArray)](Basis_GetExtrapolationMatrices_CVnOyevNxorfJw47bSyZ5g.md 'BoSSS.Foundation.Basis.GetExtrapolationMatrices(int[,], ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray)') |  |
| [GetHashCode()](Basis_GetHashCode().md 'BoSSS.Foundation.Basis.GetHashCode()') | default implementation;<br/> |
| [GetLength(int)](Basis_GetLength_YZhrhhKz8oq0QdlpCQa1DQ.md 'BoSSS.Foundation.Basis.GetLength(int)') | returns the number of basis functions in the cell [jCell](Basis_GetLength_YZhrhhKz8oq0QdlpCQa1DQ.md#BoSSS_Foundation_Basis_GetLength(int)_jCell 'BoSSS.Foundation.Basis.GetLength(int).jCell');<br/> |
| [GetPolynomialIndicesForDegree(int, int)](Basis_GetPolynomialIndicesForDegree_2zbFMbBTyTJAgHcOQpC2uA.md 'BoSSS.Foundation.Basis.GetPolynomialIndicesForDegree(int, int)') | Returns at list of indices into [Polynomials](Basis_Polynomials.md 'BoSSS.Foundation.Basis.Polynomials')[$iKref], where<br/>$iKref ist the reference element index for cell [jCell](Basis_GetPolynomialIndicesForDegree_2zbFMbBTyTJAgHcOQpC2uA.md#BoSSS_Foundation_Basis_GetPolynomialIndicesForDegree(int_int)_jCell 'BoSSS.Foundation.Basis.GetPolynomialIndicesForDegree(int, int).jCell').<br/>In particular, returns the indices of all polynomials with the given<br/>[degree](Basis_GetPolynomialIndicesForDegree_2zbFMbBTyTJAgHcOQpC2uA.md#BoSSS_Foundation_Basis_GetPolynomialIndicesForDegree(int_int)_degree 'BoSSS.Foundation.Basis.GetPolynomialIndicesForDegree(int, int).degree').<br/> |
| [IsSubBasis(Basis)](Basis_IsSubBasis_jCnpmWW0jDKMa0dooDpB1Q.md 'BoSSS.Foundation.Basis.IsSubBasis(BoSSS.Foundation.Basis)') | Checks if this [Basis](Basis.md 'BoSSS.Foundation.Basis') is a sub-basis of another basis ([other](Basis_IsSubBasis_jCnpmWW0jDKMa0dooDpB1Q.md#BoSSS_Foundation_Basis_IsSubBasis(BoSSS_Foundation_Basis)_other 'BoSSS.Foundation.Basis.IsSubBasis(BoSSS.Foundation.Basis).other')).<br/>This is the case if, and only if, the [Polynomials](Basis_Polynomials.md 'BoSSS.Foundation.Basis.Polynomials')-array (lets say, of length N) of<br/>this object is equal to the "0 to N-1" subarray of [other](Basis_IsSubBasis_jCnpmWW0jDKMa0dooDpB1Q.md#BoSSS_Foundation_Basis_IsSubBasis(BoSSS_Foundation_Basis)_other 'BoSSS.Foundation.Basis.IsSubBasis(BoSSS.Foundation.Basis).other').<br/>The comparison of the array entries is done by using (see <br/>[Equals(object)](Polynomial_Equals_R+e2MhG13slD8hn8eWqsVg.md 'BoSSS.Foundation.Grid.Polynomial.Equals(object)')).<br/> |
