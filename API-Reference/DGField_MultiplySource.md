#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.MultiplySource Class
a nonlinear source, which multiplies two DG fields, used by  
[ProjectProduct(double, DGField, DGField, CellMask)](DGField_ProjectProduct_0QIM88rRDj0vaN4aTW+pDQ.md 'BoSSS.Foundation.DGField.ProjectProduct(double, BoSSS.Foundation.DGField, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.CellMask)');  
```csharp
protected class DGField.MultiplySource :
BoSSS.Foundation.INonlinearSource,
BoSSS.Foundation.IEquationComponent
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; MultiplySource  

Implements [INonlinearSource](INonlinearSource.md 'BoSSS.Foundation.INonlinearSource'), [IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent')  

| Properties | |
| :--- | :--- |
| [ArgumentOrdering](DGField_MultiplySource_ArgumentOrdering.md 'BoSSS.Foundation.DGField.MultiplySource.ArgumentOrdering') | always equal to { "a", "b" }, i.e. the variables that are multiplied.<br/> |
| [ParameterOrdering](DGField_MultiplySource_ParameterOrdering.md 'BoSSS.Foundation.DGField.MultiplySource.ParameterOrdering') | no parameters, always null.<br/> |

| Methods | |
| :--- | :--- |
| [Source(double, MultidimensionalArray, MultidimensionalArray[], int, int, int, MultidimensionalArray)](DGField_MultiplySource_Source_3ZXIF9yF9aH5igqiJk7Bog.md 'BoSSS.Foundation.DGField.MultiplySource.Source(double, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray[], int, int, int, ilPSP.MultidimensionalArray)') | multiplication of [U](DGField_MultiplySource_Source_3ZXIF9yF9aH5igqiJk7Bog.md#BoSSS_Foundation_DGField_MultiplySource_Source(double_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___int_int_int_ilPSP_MultidimensionalArray)_U 'BoSSS.Foundation.DGField.MultiplySource.Source(double, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray[], int, int, int, ilPSP.MultidimensionalArray).U')[0] and [U](DGField_MultiplySource_Source_3ZXIF9yF9aH5igqiJk7Bog.md#BoSSS_Foundation_DGField_MultiplySource_Source(double_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___int_int_int_ilPSP_MultidimensionalArray)_U 'BoSSS.Foundation.DGField.MultiplySource.Source(double, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray[], int, int, int, ilPSP.MultidimensionalArray).U')[1].<br/> |
