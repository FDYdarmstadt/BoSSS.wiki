#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.operator /(DGField, double) Operator
multiplies a dg field by 1 over [alpha](DGField_op_Division_BHKYbmaCVu39NjVAGO3Uqw.md#BoSSS_Foundation_DGField_op_Division(BoSSS_Foundation_DGField_double)_alpha 'BoSSS.Foundation.DGField.op_Division(BoSSS.Foundation.DGField, double).alpha')
```csharp
public static BoSSS.Foundation.DGField operator /(BoSSS.Foundation.DGField f, double alpha);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_op_Division(BoSSS_Foundation_DGField_double)_f'></a>
`f` [DGField](DGField.md 'BoSSS.Foundation.DGField')  
  
<a name='BoSSS_Foundation_DGField_op_Division(BoSSS_Foundation_DGField_double)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
#### Returns
[DGField](DGField.md 'BoSSS.Foundation.DGField')  
### Remarks
Using this method will allocate a new Field;  
to avoid memory allocation, use [Scale(double)](DGField_Scale_nQRoX+bbGq6t_sNK5k0G7w.md 'BoSSS.Foundation.DGField.Scale(double)');  
