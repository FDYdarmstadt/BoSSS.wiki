#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.ScaleAndAcc(DGField, double) Method
set this field to be the (weighted) average with the field  
[other](DGField_ScaleAndAcc_RXx+fv0JFud6DVpQCv99_w.md#BoSSS_Foundation_DGField_ScaleAndAcc(BoSSS_Foundation_DGField_double)_other 'BoSSS.Foundation.DGField.ScaleAndAcc(BoSSS.Foundation.DGField, double).other'); The basis of the [other](DGField_ScaleAndAcc_RXx+fv0JFud6DVpQCv99_w.md#BoSSS_Foundation_DGField_ScaleAndAcc(BoSSS_Foundation_DGField_double)_other 'BoSSS.Foundation.DGField.ScaleAndAcc(BoSSS.Foundation.DGField, double).other')[alpha](DGField_ScaleAndAcc_RXx+fv0JFud6DVpQCv99_w.md#BoSSS_Foundation_DGField_ScaleAndAcc(BoSSS_Foundation_DGField_double)_alpha 'BoSSS.Foundation.DGField.ScaleAndAcc(BoSSS.Foundation.DGField, double).alpha'); Optional: The weighting factor. 0.5 (default) for average, 1 for copy of other [alpha](DGField_ScaleAndAcc_RXx+fv0JFud6DVpQCv99_w.md#BoSSS_Foundation_DGField_ScaleAndAcc(BoSSS_Foundation_DGField_double)_alpha 'BoSSS.Foundation.DGField.ScaleAndAcc(BoSSS.Foundation.DGField, double).alpha')  
field must be contained in the basis of this field (see  
[Basis](DGField_Basis.md 'BoSSS.Foundation.DGField.Basis'));  
```csharp
public virtual void ScaleAndAcc(BoSSS.Foundation.DGField other, double alpha=0.5);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_ScaleAndAcc(BoSSS_Foundation_DGField_double)_other'></a>
`other` [DGField](DGField.md 'BoSSS.Foundation.DGField')  
  
<a name='BoSSS_Foundation_DGField_ScaleAndAcc(BoSSS_Foundation_DGField_double)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
