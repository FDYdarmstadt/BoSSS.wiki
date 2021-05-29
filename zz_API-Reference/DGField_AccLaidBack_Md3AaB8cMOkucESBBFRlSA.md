#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.AccLaidBack(double, DGField, CellMask) Method
'laxly' accumulation of another DG field to this field.  
```csharp
public virtual void AccLaidBack(double mult, BoSSS.Foundation.DGField a, BoSSS.Foundation.Grid.CellMask cm);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_AccLaidBack(double_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask)_mult'></a>
`mult` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='BoSSS_Foundation_DGField_AccLaidBack(double_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask)_a'></a>
`a` [DGField](DGField.md 'BoSSS.Foundation.DGField')  
  
<a name='BoSSS_Foundation_DGField_AccLaidBack(double_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask)_cm'></a>
`cm` [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
optional cell mask, null indicates the whole domain  
  
### Remarks
in comparison to [Acc(double, DGField, CellMask)](DGField_Acc_q4gv7AEsFurX4CW5a8MDng.md 'BoSSS.Foundation.DGField.Acc(double, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.CellMask)'), the DG  
basis of [a](DGField_AccLaidBack_Md3AaB8cMOkucESBBFRlSA.md#BoSSS_Foundation_DGField_AccLaidBack(double_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask)_a 'BoSSS.Foundation.DGField.AccLaidBack(double, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.CellMask).a') and this basis are not required to match exactly.  
