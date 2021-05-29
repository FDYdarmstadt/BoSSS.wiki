#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[Polynomial](Polynomial.md 'BoSSS.Foundation.Grid.Polynomial')
## Polynomial.Evaluate(MultidimensionalArray, NodeSet) Method
A vectorized evaluation of this polynomial at specific nodes.  
```csharp
public void Evaluate(ilPSP.MultidimensionalArray result, BoSSS.Foundation.NodeSet LocalPoints);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Polynomial_Evaluate(ilPSP_MultidimensionalArray_BoSSS_Foundation_NodeSet)_result'></a>
`result` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Dimension must be 1;  
On exit, the k-th entry contains the value of the polynomial   
at the point [LocalPoints](Polynomial_Evaluate_41XTauTWaf9RB9TaGEo8hQ.md#BoSSS_Foundation_Grid_Polynomial_Evaluate(ilPSP_MultidimensionalArray_BoSSS_Foundation_NodeSet)_LocalPoints 'BoSSS.Foundation.Grid.Polynomial.Evaluate(ilPSP.MultidimensionalArray, BoSSS.Foundation.NodeSet).LocalPoints')[k,:];  
  
<a name='BoSSS_Foundation_Grid_Polynomial_Evaluate(ilPSP_MultidimensionalArray_BoSSS_Foundation_NodeSet)_LocalPoints'></a>
`LocalPoints` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
Points at which the polynomial should be evaluated;  
1st index: Point index; 2nd index: spatial coordinate index,  
0,1 for 2D and 0,1,2 for 3D;  
  
