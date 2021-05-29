#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.Divergence&lt;T&gt;(double, VectorField&lt;T&gt;, CellMask) Method
accumulates the divergence of vector field [vec](DGField_Divergence_ObLIhOhNAXTDUUjN1IeXCQ.md#BoSSS_Foundation_DGField_Divergence_T_(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_CellMask)_vec 'BoSSS.Foundation.DGField.Divergence&lt;T&gt;(double, BoSSS.Foundation.VectorField&lt;T&gt;, BoSSS.Foundation.Grid.CellMask).vec')  
times [alpha](DGField_Divergence_ObLIhOhNAXTDUUjN1IeXCQ.md#BoSSS_Foundation_DGField_Divergence_T_(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_CellMask)_alpha 'BoSSS.Foundation.DGField.Divergence&lt;T&gt;(double, BoSSS.Foundation.VectorField&lt;T&gt;, BoSSS.Foundation.Grid.CellMask).alpha') to this field.  
```csharp
public void Divergence<T>(double alpha, BoSSS.Foundation.VectorField<T> vec, BoSSS.Foundation.Grid.CellMask em=null)
    where T : BoSSS.Foundation.DGField;
```
#### Type parameters
<a name='BoSSS_Foundation_DGField_Divergence_T_(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_CellMask)_T'></a>
`T`  
  
#### Parameters
<a name='BoSSS_Foundation_DGField_Divergence_T_(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_CellMask)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='BoSSS_Foundation_DGField_Divergence_T_(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_CellMask)_vec'></a>
`vec` [BoSSS.Foundation.VectorField&lt;](VectorField_T_.md 'BoSSS.Foundation.VectorField&lt;T&gt;')[T](DGField_Divergence_ObLIhOhNAXTDUUjN1IeXCQ.md#BoSSS_Foundation_DGField_Divergence_T_(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_CellMask)_T 'BoSSS.Foundation.DGField.Divergence&lt;T&gt;(double, BoSSS.Foundation.VectorField&lt;T&gt;, BoSSS.Foundation.Grid.CellMask).T')[&gt;](VectorField_T_.md 'BoSSS.Foundation.VectorField&lt;T&gt;')  
  
<a name='BoSSS_Foundation_DGField_Divergence_T_(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_CellMask)_em'></a>
`em` [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
  
### Remarks
This method is based on [Derivative(double, DGField, int, CellMask)](DGField_Derivative_dlnaJFMvC465rbIw569mAw.md 'BoSSS.Foundation.DGField.Derivative(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.CellMask)');  
