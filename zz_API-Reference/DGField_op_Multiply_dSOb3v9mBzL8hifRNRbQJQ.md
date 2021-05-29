#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.operator *(double, DGField) Operator
multiplies a dg field with a constant  
```csharp
public static BoSSS.Foundation.DGField operator *(double alpha, BoSSS.Foundation.DGField f);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_op_Multiply(double_BoSSS_Foundation_DGField)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='BoSSS_Foundation_DGField_op_Multiply(double_BoSSS_Foundation_DGField)_f'></a>
`f` [DGField](DGField.md 'BoSSS.Foundation.DGField')  
  
#### Returns
[DGField](DGField.md 'BoSSS.Foundation.DGField')  
### Remarks
Using this method will allocate a new Field;  
to avoid memory allocation, use [Scale(double)](DGField_Scale_nQRoX+bbGq6t_sNK5k0G7w.md 'BoSSS.Foundation.DGField.Scale(double)');  
