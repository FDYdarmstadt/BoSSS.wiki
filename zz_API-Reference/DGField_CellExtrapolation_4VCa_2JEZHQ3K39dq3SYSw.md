#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.CellExtrapolation&lt;T,U&gt;(int[,], T, U) Method
Polynomial extrapolation between cells.  
```csharp
public virtual void CellExtrapolation<T,U>(int[,] CellPairs, T scl=default(T), U beta=default(U))
    where T : System.Collections.Generic.IList<double>
    where U : System.Collections.Generic.IList<double>;
```
#### Type parameters
<a name='BoSSS_Foundation_DGField_CellExtrapolation_T_U_(int____T_U)_T'></a>
`T`  
  
<a name='BoSSS_Foundation_DGField_CellExtrapolation_T_U_(int____T_U)_U'></a>
`U`  
  
#### Parameters
<a name='BoSSS_Foundation_DGField_CellExtrapolation_T_U_(int____T_U)_CellPairs'></a>
`CellPairs` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
A list of which cells should be extrapolated to which cells. <br />  
1st index: enumeration;<br />  
2nd index, in the range of 0 to 1: 0: cell to extrapolate from (source), i.e. values in this cell remain unchanged.  
1: cell to extrapolate to (target), the values in this cell will be the polynomial continuation of the "cell to extrapolate from".  
  
<a name='BoSSS_Foundation_DGField_CellExtrapolation_T_U_(int____T_U)_scl'></a>
`scl` [T](DGField_CellExtrapolation_4VCa_2JEZHQ3K39dq3SYSw.md#BoSSS_Foundation_DGField_CellExtrapolation_T_U_(int____T_U)_T 'BoSSS.Foundation.DGField.CellExtrapolation&lt;T,U&gt;(int[,], T, U).T')  
optional scaling for the target cells  
  
<a name='BoSSS_Foundation_DGField_CellExtrapolation_T_U_(int____T_U)_beta'></a>
`beta` [U](DGField_CellExtrapolation_4VCa_2JEZHQ3K39dq3SYSw.md#BoSSS_Foundation_DGField_CellExtrapolation_T_U_(int____T_U)_U 'BoSSS.Foundation.DGField.CellExtrapolation&lt;T,U&gt;(int[,], T, U).U')  
optional input scaling scaling for the target cells  
  
