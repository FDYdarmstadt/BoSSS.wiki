#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[ConventionalDGField](ConventionalDGField.md 'BoSSS.Foundation.ConventionalDGField')
## ConventionalDGField.L2NormPerMode(int, CellMask) Method
computes the L2 - norm based on Parceval's equality, for a specific  
polynomial degree [deg](ConventionalDGField_L2NormPerMode__SYH_Hkv8z_IRClYvBhc8w.md#BoSSS_Foundation_ConventionalDGField_L2NormPerMode(int_BoSSS_Foundation_Grid_CellMask)_deg 'BoSSS.Foundation.ConventionalDGField.L2NormPerMode(int, BoSSS.Foundation.Grid.CellMask).deg').  
```csharp
public virtual double L2NormPerMode(int deg, BoSSS.Foundation.Grid.CellMask _cm=null);
```
#### Parameters
<a name='BoSSS_Foundation_ConventionalDGField_L2NormPerMode(int_BoSSS_Foundation_Grid_CellMask)_deg'></a>
`deg` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_ConventionalDGField_L2NormPerMode(int_BoSSS_Foundation_Grid_CellMask)__cm'></a>
`_cm` [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
  
#### Returns
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
### Remarks
exploiting Parcevals equality for orthonormal systems, this  
function is (should be?) much faster than   
[L2Norm(CellMask)](DGField_L2Norm_8Qoi7x_QaS64jwZiLxcBpA.md 'BoSSS.Foundation.DGField.L2Norm(BoSSS.Foundation.Grid.CellMask)')
