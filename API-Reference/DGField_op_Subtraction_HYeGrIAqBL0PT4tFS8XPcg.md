#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.operator -(DGField, DGField) Operator
subtracts two field;  
```csharp
public static BoSSS.Foundation.DGField operator -(BoSSS.Foundation.DGField a, BoSSS.Foundation.DGField b);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_op_Subtraction(BoSSS_Foundation_DGField_BoSSS_Foundation_DGField)_a'></a>
`a` [DGField](DGField.md 'BoSSS.Foundation.DGField')  
  
<a name='BoSSS_Foundation_DGField_op_Subtraction(BoSSS_Foundation_DGField_BoSSS_Foundation_DGField)_b'></a>
`b` [DGField](DGField.md 'BoSSS.Foundation.DGField')  
  
#### Returns
[DGField](DGField.md 'BoSSS.Foundation.DGField')  
### Remarks
Using this method will allocate a new Field;  
to avoid memory allocation, use [Acc(double, DGField)](DGField_Acc_Un4eMo3sT4k7p5RCSExG3A.md 'BoSSS.Foundation.DGField.Acc(double, BoSSS.Foundation.DGField)');  
