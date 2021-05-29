#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.Derivative(double, DGField, int) Method
accumulates the derivative of DG field [f](DGField_Derivative_Cq8ndkPWj1dmB4UHsp9QZg.md#BoSSS_Foundation_DGField_Derivative(double_BoSSS_Foundation_DGField_int)_f 'BoSSS.Foundation.DGField.Derivative(double, BoSSS.Foundation.DGField, int).f')   
(along the [d](DGField_Derivative_Cq8ndkPWj1dmB4UHsp9QZg.md#BoSSS_Foundation_DGField_Derivative(double_BoSSS_Foundation_DGField_int)_d 'BoSSS.Foundation.DGField.Derivative(double, BoSSS.Foundation.DGField, int).d')-th axis) times [alpha](DGField_Derivative_Cq8ndkPWj1dmB4UHsp9QZg.md#BoSSS_Foundation_DGField_Derivative(double_BoSSS_Foundation_DGField_int)_alpha 'BoSSS.Foundation.DGField.Derivative(double, BoSSS.Foundation.DGField, int).alpha')  
to this field, i.e. <br />  
this = this + [alpha](DGField_Derivative_Cq8ndkPWj1dmB4UHsp9QZg.md#BoSSS_Foundation_DGField_Derivative(double_BoSSS_Foundation_DGField_int)_alpha 'BoSSS.Foundation.DGField.Derivative(double, BoSSS.Foundation.DGField, int).alpha')* \f$ \frac{\partial}{\partial x_d} \f$ [f](DGField_Derivative_Cq8ndkPWj1dmB4UHsp9QZg.md#BoSSS_Foundation_DGField_Derivative(double_BoSSS_Foundation_DGField_int)_f 'BoSSS.Foundation.DGField.Derivative(double, BoSSS.Foundation.DGField, int).f');  
```csharp
public virtual void Derivative(double alpha, BoSSS.Foundation.DGField f, int d);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_Derivative(double_BoSSS_Foundation_DGField_int)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
scaling of [f](DGField_Derivative_Cq8ndkPWj1dmB4UHsp9QZg.md#BoSSS_Foundation_DGField_Derivative(double_BoSSS_Foundation_DGField_int)_f 'BoSSS.Foundation.DGField.Derivative(double, BoSSS.Foundation.DGField, int).f');  
  
<a name='BoSSS_Foundation_DGField_Derivative(double_BoSSS_Foundation_DGField_int)_f'></a>
`f` [DGField](DGField.md 'BoSSS.Foundation.DGField')  
  
<a name='BoSSS_Foundation_DGField_Derivative(double_BoSSS_Foundation_DGField_int)_d'></a>
`d` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
0 for the x-derivative, 1 for the y-derivative, 2 for the z-derivative  
  
