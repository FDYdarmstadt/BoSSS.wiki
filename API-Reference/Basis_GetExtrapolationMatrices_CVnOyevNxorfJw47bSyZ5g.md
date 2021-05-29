#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[Basis](Basis.md 'BoSSS.Foundation.Basis')
## Basis.GetExtrapolationMatrices(int[,], MultidimensionalArray, MultidimensionalArray) Method
```csharp
public void GetExtrapolationMatrices(int[,] CellPairs, ilPSP.MultidimensionalArray M, ilPSP.MultidimensionalArray Minv=null);
```
#### Parameters
<a name='BoSSS_Foundation_Basis_GetExtrapolationMatrices(int____ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_CellPairs'></a>
`CellPairs` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
1st index: list of cells <br />  
2nd index: in {0, 1}  
  
<a name='BoSSS_Foundation_Basis_GetExtrapolationMatrices(int____ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_M'></a>
`M` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
1st index: corresponds with 1st index of [CellPairs](Basis_GetExtrapolationMatrices_CVnOyevNxorfJw47bSyZ5g.md#BoSSS_Foundation_Basis_GetExtrapolationMatrices(int____ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_CellPairs 'BoSSS.Foundation.Basis.GetExtrapolationMatrices(int[,], ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray).CellPairs')<br />  
2nd index: matrix row index <br />  
3rd index: matrix column index  
  
<a name='BoSSS_Foundation_Basis_GetExtrapolationMatrices(int____ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_Minv'></a>
`Minv` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
the inverse of [M](Basis_GetExtrapolationMatrices_CVnOyevNxorfJw47bSyZ5g.md#BoSSS_Foundation_Basis_GetExtrapolationMatrices(int____ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_M 'BoSSS.Foundation.Basis.GetExtrapolationMatrices(int[,], ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray).M')
  
### Remarks
Let \f$ K_j \f$ and \f$ K_i \f$ be two different cells with a linear-affine   
transformation to the reference element.  
Here, \f$ j \f$=[CellPairs](Basis_GetExtrapolationMatrices_CVnOyevNxorfJw47bSyZ5g.md#BoSSS_Foundation_Basis_GetExtrapolationMatrices(int____ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_CellPairs 'BoSSS.Foundation.Basis.GetExtrapolationMatrices(int[,], ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray).CellPairs')[a,0] and \f$ i \f$=[CellPairs](Basis_GetExtrapolationMatrices_CVnOyevNxorfJw47bSyZ5g.md#BoSSS_Foundation_Basis_GetExtrapolationMatrices(int____ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_CellPairs 'BoSSS.Foundation.Basis.GetExtrapolationMatrices(int[,], ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray).CellPairs')[a,1].   
The DG-basis in these cells can uniquely be represented as  
\f[   
\phi_{j n} (\vec{x}) = p_n (\vec{x}) \vec{1}_{K_j} (\vec{x})  
\textrm{ and }  
\phi_{i m} (\vec{x}) = q_m (\vec{x}) \vec{1}_{K_i} (\vec{x})  
\f]  
where \f$ \vec{1}_X \f$ denotes the characteristic function for set \f$ X \f$  
and \f$ p_n\f$  and \f$ p_m\f$  are polynomials.  
Then, for the output \f$ M \f$ =[M](Basis_GetExtrapolationMatrices_CVnOyevNxorfJw47bSyZ5g.md#BoSSS_Foundation_Basis_GetExtrapolationMatrices(int____ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_M 'BoSSS.Foundation.Basis.GetExtrapolationMatrices(int[,], ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray).M')[a,-,-] fulfills  
\f[   
\phi_{j n} + \sum_{m} M_{m n} \phi_{i m}  
=  
p_n \vec{1}_{K_j \cup K_i}  
\f]  
