#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[VectorField&lt;T&gt;](VectorField_T_.md 'BoSSS.Foundation.VectorField&lt;T&gt;')
## VectorField&lt;T&gt;.Gradient(double, DGField, CellMask) Method
this = this + [alpha](VectorField_T__Gradient_nNmBRZxp2vO7MZUOa583pg.md#BoSSS_Foundation_VectorField_T__Gradient(double_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask)_alpha 'BoSSS.Foundation.VectorField&lt;T&gt;.Gradient(double, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.CellMask).alpha')*Gradient of  
[f](VectorField_T__Gradient_nNmBRZxp2vO7MZUOa583pg.md#BoSSS_Foundation_VectorField_T__Gradient(double_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask)_f 'BoSSS.Foundation.VectorField&lt;T&gt;.Gradient(double, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.CellMask).f')
```csharp
public void Gradient(double alpha, BoSSS.Foundation.DGField f, BoSSS.Foundation.Grid.CellMask em=null);
```
#### Parameters
<a name='BoSSS_Foundation_VectorField_T__Gradient(double_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
scaling
  
<a name='BoSSS_Foundation_VectorField_T__Gradient(double_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask)_f'></a>
`f` [DGField](DGField.md 'BoSSS.Foundation.DGField')  
  
<a name='BoSSS_Foundation_VectorField_T__Gradient(double_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask)_em'></a>
`em` [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
optional mask, null is the full domain  
  
### Remarks
this function is based on the  
[Derivative(double, DGField, int, CellMask)](DGField_Derivative_dlnaJFMvC465rbIw569mAw.md 'BoSSS.Foundation.DGField.Derivative(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.CellMask)')-method  
