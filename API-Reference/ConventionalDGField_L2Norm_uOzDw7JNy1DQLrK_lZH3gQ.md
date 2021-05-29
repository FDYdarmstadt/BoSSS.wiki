#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[ConventionalDGField](ConventionalDGField.md 'BoSSS.Foundation.ConventionalDGField')
## ConventionalDGField.L2Norm(CellMask) Method
computes the L2 - norm based on Parceval's equality  
```csharp
public override double L2Norm(BoSSS.Foundation.Grid.CellMask cm);
```
#### Parameters
<a name='BoSSS_Foundation_ConventionalDGField_L2Norm(BoSSS_Foundation_Grid_CellMask)_cm'></a>
`cm` [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
  
#### Returns
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
### Remarks
exploiting Parcevals equality for orthonormal systems, this  
function is (should be?) much faster than   
[L2Norm(CellMask)](DGField_L2Norm_8Qoi7x_QaS64jwZiLxcBpA.md 'BoSSS.Foundation.DGField.L2Norm(BoSSS.Foundation.Grid.CellMask)')
