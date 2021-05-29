#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.Acc(double, DGField, CellMask) Method
accumulates an other field, [a](DGField_Acc_q4gv7AEsFurX4CW5a8MDng.md#BoSSS_Foundation_DGField_Acc(double_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask)_a 'BoSSS.Foundation.DGField.Acc(double, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.CellMask).a')*[mult](DGField_Acc_q4gv7AEsFurX4CW5a8MDng.md#BoSSS_Foundation_DGField_Acc(double_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask)_mult 'BoSSS.Foundation.DGField.Acc(double, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.CellMask).mult') to this field;  
```csharp
public virtual void Acc(double mult, BoSSS.Foundation.DGField a, BoSSS.Foundation.Grid.CellMask cm);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_Acc(double_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask)_mult'></a>
`mult` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='BoSSS_Foundation_DGField_Acc(double_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask)_a'></a>
`a` [DGField](DGField.md 'BoSSS.Foundation.DGField')  
  
<a name='BoSSS_Foundation_DGField_Acc(double_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask)_cm'></a>
`cm` [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
optional cell mask, null indicates the whole domain  
  
### Remarks
the basis of [a](DGField_Acc_q4gv7AEsFurX4CW5a8MDng.md#BoSSS_Foundation_DGField_Acc(double_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask)_a 'BoSSS.Foundation.DGField.Acc(double, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.CellMask).a') and of this field must be equal!  
