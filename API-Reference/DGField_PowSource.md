#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.PowSource Class
a nonlinear source, which takes the power of some DG field,   
used by [ProjectPow(double, DGField, double, CellMask)](DGField_ProjectPow_yJF7yCABIyFCkmDBrjtI7A.md 'BoSSS.Foundation.DGField.ProjectPow(double, BoSSS.Foundation.DGField, double, BoSSS.Foundation.Grid.CellMask)');  
```csharp
protected class DGField.PowSource :
BoSSS.Foundation.INonlinearSource,
BoSSS.Foundation.IEquationComponent
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; PowSource  

Implements [INonlinearSource](INonlinearSource.md 'BoSSS.Foundation.INonlinearSource'), [IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent')  

| Constructors | |
| :--- | :--- |
| [PowSource(double)](DGField_PowSource__ctor_xofpYXYa6Qq6oMXb81FeWw.md 'BoSSS.Foundation.DGField.PowSource.PowSource(double)') | no text.<br/> |

| Properties | |
| :--- | :--- |
| [ArgumentOrdering](DGField_PowSource_ArgumentOrdering.md 'BoSSS.Foundation.DGField.PowSource.ArgumentOrdering') | always equal to { "a", "b" }, i.e. the variables that are multiplied.<br/> |
| [ParameterOrdering](DGField_PowSource_ParameterOrdering.md 'BoSSS.Foundation.DGField.PowSource.ParameterOrdering') | no parameters, always null.<br/> |

| Methods | |
| :--- | :--- |
| [Source(double, MultidimensionalArray, MultidimensionalArray[], int, int, int, MultidimensionalArray)](DGField_PowSource_Source_A5HtbxEHglF6psmuMZZMWw.md 'BoSSS.Foundation.DGField.PowSource.Source(double, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray[], int, int, int, ilPSP.MultidimensionalArray)') | multiplication of [U](DGField_PowSource_Source_A5HtbxEHglF6psmuMZZMWw.md#BoSSS_Foundation_DGField_PowSource_Source(double_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___int_int_int_ilPSP_MultidimensionalArray)_U 'BoSSS.Foundation.DGField.PowSource.Source(double, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray[], int, int, int, ilPSP.MultidimensionalArray).U')[0] and [U](DGField_PowSource_Source_A5HtbxEHglF6psmuMZZMWw.md#BoSSS_Foundation_DGField_PowSource_Source(double_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___int_int_int_ilPSP_MultidimensionalArray)_U 'BoSSS.Foundation.DGField.PowSource.Source(double, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray[], int, int, int, ilPSP.MultidimensionalArray).U')[1].<br/> |
