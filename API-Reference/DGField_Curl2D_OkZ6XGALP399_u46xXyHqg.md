#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.Curl2D&lt;T&gt;(double, VectorField&lt;T&gt;) Method
accumulates the curl of 2D DG vector field [vec](DGField_Curl2D_OkZ6XGALP399_u46xXyHqg.md#BoSSS_Foundation_DGField_Curl2D_T_(double_BoSSS_Foundation_VectorField_T_)_vec 'BoSSS.Foundation.DGField.Curl2D&lt;T&gt;(double, BoSSS.Foundation.VectorField&lt;T&gt;).vec')   
 times [alpha](DGField_Curl2D_OkZ6XGALP399_u46xXyHqg.md#BoSSS_Foundation_DGField_Curl2D_T_(double_BoSSS_Foundation_VectorField_T_)_alpha 'BoSSS.Foundation.DGField.Curl2D&lt;T&gt;(double, BoSSS.Foundation.VectorField&lt;T&gt;).alpha')  
to this vector field, i.e. <br />  
this = this + [alpha](DGField_Curl2D_OkZ6XGALP399_u46xXyHqg.md#BoSSS_Foundation_DGField_Curl2D_T_(double_BoSSS_Foundation_VectorField_T_)_alpha 'BoSSS.Foundation.DGField.Curl2D&lt;T&gt;(double, BoSSS.Foundation.VectorField&lt;T&gt;).alpha')* Curl([vec](DGField_Curl2D_OkZ6XGALP399_u46xXyHqg.md#BoSSS_Foundation_DGField_Curl2D_T_(double_BoSSS_Foundation_VectorField_T_)_vec 'BoSSS.Foundation.DGField.Curl2D&lt;T&gt;(double, BoSSS.Foundation.VectorField&lt;T&gt;).vec'))  
```csharp
public void Curl2D<T>(double alpha, BoSSS.Foundation.VectorField<T> vec)
    where T : BoSSS.Foundation.DGField;
```
#### Type parameters
<a name='BoSSS_Foundation_DGField_Curl2D_T_(double_BoSSS_Foundation_VectorField_T_)_T'></a>
`T`  
  
#### Parameters
<a name='BoSSS_Foundation_DGField_Curl2D_T_(double_BoSSS_Foundation_VectorField_T_)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='BoSSS_Foundation_DGField_Curl2D_T_(double_BoSSS_Foundation_VectorField_T_)_vec'></a>
`vec` [BoSSS.Foundation.VectorField&lt;](VectorField_T_.md 'BoSSS.Foundation.VectorField&lt;T&gt;')[T](DGField_Curl2D_OkZ6XGALP399_u46xXyHqg.md#BoSSS_Foundation_DGField_Curl2D_T_(double_BoSSS_Foundation_VectorField_T_)_T 'BoSSS.Foundation.DGField.Curl2D&lt;T&gt;(double, BoSSS.Foundation.VectorField&lt;T&gt;).T')[&gt;](VectorField_T_.md 'BoSSS.Foundation.VectorField&lt;T&gt;')  
  
### Remarks
This method is based on  
[Derivative(double, DGField, int)](DGField_Derivative_Cq8ndkPWj1dmB4UHsp9QZg.md 'BoSSS.Foundation.DGField.Derivative(double, BoSSS.Foundation.DGField, int)'), i.e. it  
calculates derivatives by analytic cell-by-cell derivation of the  
DG polynomials;  
#### See Also
- [Curl3D(double, VectorField&lt;T&gt;, CellMask)](VectorField_T__Curl3D_7yY31QM_8q4dTpbRj3BmQw.md 'BoSSS.Foundation.VectorField&lt;T&gt;.Curl3D(double, BoSSS.Foundation.VectorField&lt;T&gt;, BoSSS.Foundation.Grid.CellMask)')
