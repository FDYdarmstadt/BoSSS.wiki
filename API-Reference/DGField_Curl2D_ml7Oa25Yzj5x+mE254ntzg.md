#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.Curl2D&lt;T&gt;(double, VectorField&lt;T&gt;, CellMask) Method
accumulates the curl of a 2D DG vector field [vec](DGField_Curl2D_ml7Oa25Yzj5x+mE254ntzg.md#BoSSS_Foundation_DGField_Curl2D_T_(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_CellMask)_vec 'BoSSS.Foundation.DGField.Curl2D&lt;T&gt;(double, BoSSS.Foundation.VectorField&lt;T&gt;, BoSSS.Foundation.Grid.CellMask).vec')   
 times [alpha](DGField_Curl2D_ml7Oa25Yzj5x+mE254ntzg.md#BoSSS_Foundation_DGField_Curl2D_T_(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_CellMask)_alpha 'BoSSS.Foundation.DGField.Curl2D&lt;T&gt;(double, BoSSS.Foundation.VectorField&lt;T&gt;, BoSSS.Foundation.Grid.CellMask).alpha')  
to this vector field, i.e. <br />  
this = this + [alpha](DGField_Curl2D_ml7Oa25Yzj5x+mE254ntzg.md#BoSSS_Foundation_DGField_Curl2D_T_(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_CellMask)_alpha 'BoSSS.Foundation.DGField.Curl2D&lt;T&gt;(double, BoSSS.Foundation.VectorField&lt;T&gt;, BoSSS.Foundation.Grid.CellMask).alpha')* Curl([vec](DGField_Curl2D_ml7Oa25Yzj5x+mE254ntzg.md#BoSSS_Foundation_DGField_Curl2D_T_(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_CellMask)_vec 'BoSSS.Foundation.DGField.Curl2D&lt;T&gt;(double, BoSSS.Foundation.VectorField&lt;T&gt;, BoSSS.Foundation.Grid.CellMask).vec'))  
```csharp
public void Curl2D<T>(double alpha, BoSSS.Foundation.VectorField<T> vec, BoSSS.Foundation.Grid.CellMask em)
    where T : BoSSS.Foundation.DGField;
```
#### Type parameters
<a name='BoSSS_Foundation_DGField_Curl2D_T_(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_CellMask)_T'></a>
`T`  
  
#### Parameters
<a name='BoSSS_Foundation_DGField_Curl2D_T_(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_CellMask)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='BoSSS_Foundation_DGField_Curl2D_T_(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_CellMask)_vec'></a>
`vec` [BoSSS.Foundation.VectorField&lt;](VectorField_T_.md 'BoSSS.Foundation.VectorField&lt;T&gt;')[T](DGField_Curl2D_ml7Oa25Yzj5x+mE254ntzg.md#BoSSS_Foundation_DGField_Curl2D_T_(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_CellMask)_T 'BoSSS.Foundation.DGField.Curl2D&lt;T&gt;(double, BoSSS.Foundation.VectorField&lt;T&gt;, BoSSS.Foundation.Grid.CellMask).T')[&gt;](VectorField_T_.md 'BoSSS.Foundation.VectorField&lt;T&gt;')  
  
<a name='BoSSS_Foundation_DGField_Curl2D_T_(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_CellMask)_em'></a>
`em` [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
An optional restriction to the domain in which the derivative is  
computed (it may, e.g. be only required in boundary cells, so a  
computation over the whole domain would be a waste of computational  
power. A proper execution mask for this case would be e.g.   
[BoSSS.Foundation.Grid.GridData.BoundaryCells](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Foundation.Grid.GridData.BoundaryCells 'BoSSS.Foundation.Grid.GridData.BoundaryCells').)<br />  
if null, the computation is carried out in the whole domain  
  
### Remarks
This method is based on  
[Derivative(double, DGField, int)](DGField_Derivative_Cq8ndkPWj1dmB4UHsp9QZg.md 'BoSSS.Foundation.DGField.Derivative(double, BoSSS.Foundation.DGField, int)'), i.e. it  
calculates derivatives by analytic cell-by-cell derivation of the  
DG polynomials;  
#### See Also
- [Curl3D(double, VectorField&lt;T&gt;, CellMask)](VectorField_T__Curl3D_7yY31QM_8q4dTpbRj3BmQw.md 'BoSSS.Foundation.VectorField&lt;T&gt;.Curl3D(double, BoSSS.Foundation.VectorField&lt;T&gt;, BoSSS.Foundation.Grid.CellMask)')
