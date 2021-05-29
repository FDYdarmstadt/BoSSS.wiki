#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.QuotientSource Class
a nonlinear source, which multiplies tow DG fields, used by  
[ProjectProduct(double, DGField, DGField, CellMask)](DGField_ProjectProduct_0QIM88rRDj0vaN4aTW+pDQ.md 'BoSSS.Foundation.DGField.ProjectProduct(double, BoSSS.Foundation.DGField, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.CellMask)');  
```csharp
protected class DGField.QuotientSource :
BoSSS.Foundation.INonlinearSource,
BoSSS.Foundation.IEquationComponent
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; QuotientSource  

Implements [INonlinearSource](INonlinearSource.md 'BoSSS.Foundation.INonlinearSource'), [IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent')  

| Properties | |
| :--- | :--- |
| [ArgumentOrdering](DGField_QuotientSource_ArgumentOrdering.md 'BoSSS.Foundation.DGField.QuotientSource.ArgumentOrdering') | always equal to { "a", "b" }, i.e. the variables form which the<br/>fraction a/b is computed.<br/> |
| [ParameterOrdering](DGField_QuotientSource_ParameterOrdering.md 'BoSSS.Foundation.DGField.QuotientSource.ParameterOrdering') | no parameters, always null.<br/> |

| Methods | |
| :--- | :--- |
| [Source(double, MultidimensionalArray, MultidimensionalArray[], int, int, int, MultidimensionalArray)](DGField_QuotientSource_Source_+zQzjhmSbK8_BwqNjqhYsA.md 'BoSSS.Foundation.DGField.QuotientSource.Source(double, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray[], int, int, int, ilPSP.MultidimensionalArray)') | [U](DGField_QuotientSource_Source_+zQzjhmSbK8_BwqNjqhYsA.md#BoSSS_Foundation_DGField_QuotientSource_Source(double_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___int_int_int_ilPSP_MultidimensionalArray)_U 'BoSSS.Foundation.DGField.QuotientSource.Source(double, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray[], int, int, int, ilPSP.MultidimensionalArray).U')[0] / [U](DGField_QuotientSource_Source_+zQzjhmSbK8_BwqNjqhYsA.md#BoSSS_Foundation_DGField_QuotientSource_Source(double_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___int_int_int_ilPSP_MultidimensionalArray)_U 'BoSSS.Foundation.DGField.QuotientSource.Source(double, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray[], int, int, int, ilPSP.MultidimensionalArray).U')[1]<br/>             |
