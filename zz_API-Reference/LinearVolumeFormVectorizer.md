#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature.Linear](BoSSS_Foundation_Quadrature_Linear.md 'BoSSS.Foundation.Quadrature.Linear')
## LinearVolumeFormVectorizer Class
```csharp
internal class LinearVolumeFormVectorizer :
BoSSS.Foundation.IVolumeForm_GradUxGradV,
BoSSS.Foundation.IVolumeForm,
BoSSS.Foundation.IEquationComponent,
BoSSS.Foundation.IVolumeForm_UxV,
BoSSS.Foundation.IVolumeForm_UxGradV,
BoSSS.Foundation.IVolumeForm_GradUxV,
BoSSS.Foundation.IVolumeSource_V,
BoSSS.Foundation.IVolumeSource_GradV
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; LinearVolumeFormVectorizer  

Implements [IVolumeForm_GradUxGradV](IVolumeForm_GradUxGradV.md 'BoSSS.Foundation.IVolumeForm_GradUxGradV'), [IVolumeForm](IVolumeForm.md 'BoSSS.Foundation.IVolumeForm'), [IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent'), [IVolumeForm_UxV](IVolumeForm_UxV.md 'BoSSS.Foundation.IVolumeForm_UxV'), [IVolumeForm_UxGradV](IVolumeForm_UxGradV.md 'BoSSS.Foundation.IVolumeForm_UxGradV'), [IVolumeForm_GradUxV](IVolumeForm_GradUxV.md 'BoSSS.Foundation.IVolumeForm_GradUxV'), [IVolumeSource_V](IVolumeSource_V.md 'BoSSS.Foundation.IVolumeSource_V'), [IVolumeSource_GradV](IVolumeSource_GradV.md 'BoSSS.Foundation.IVolumeSource_GradV')  

| Properties | |
| :--- | :--- |
| [ArgumentOrdering](LinearVolumeFormVectorizer_ArgumentOrdering.md 'BoSSS.Foundation.Quadrature.Linear.LinearVolumeFormVectorizer.ArgumentOrdering') | ordering of argument variables<br/> |
| [ParameterOrdering](LinearVolumeFormVectorizer_ParameterOrdering.md 'BoSSS.Foundation.Quadrature.Linear.LinearVolumeFormVectorizer.ParameterOrdering') | ordering of parameter variables<br/> |

| Methods | |
| :--- | :--- |
| [GetCoeff(double, CommonParamsVol)](LinearVolumeFormVectorizer_GetCoeff_pEPwmnwcyI5+jxcS4kprjQ.md 'BoSSS.Foundation.Quadrature.Linear.LinearVolumeFormVectorizer.GetCoeff(double, BoSSS.Foundation.CommonParamsVol)') | tests for components which are linear in v and independent of u<br/> |
| [GetCoeff(double, double, CommonParamsVol)](LinearVolumeFormVectorizer_GetCoeff_H4475O61QNmCD3FZF+56SQ.md 'BoSSS.Foundation.Quadrature.Linear.LinearVolumeFormVectorizer.GetCoeff(double, double, BoSSS.Foundation.CommonParamsVol)') | tests for components which are bilinear in u and v<br/> |
| [ToString()](LinearVolumeFormVectorizer_ToString().md 'BoSSS.Foundation.Quadrature.Linear.LinearVolumeFormVectorizer.ToString()') | Returns name of nested form.<br/> |

| Explicit Interface Implementations | |
| :--- | :--- |
| [BoSSS.Foundation.IVolumeForm_GradUxGradV.Form(VolumFormParams, MultidimensionalArray)](LinearVolumeFormVectorizer_BoSSS_Foundation_IVolumeForm_GradUxGradV_Form_EWNMBqGwW6eU1Zjzft2lOA.md 'BoSSS.Foundation.Quadrature.Linear.LinearVolumeFormVectorizer.BoSSS.Foundation.IVolumeForm_GradUxGradV.Form(BoSSS.Foundation.VolumFormParams, ilPSP.MultidimensionalArray)') | see [Form(VolumFormParams, MultidimensionalArray)](IVolumeForm_GradUxGradV_Form_7EyvHiBiPnYIxG+1Zqb4Gw.md 'BoSSS.Foundation.IVolumeForm_GradUxGradV.Form(BoSSS.Foundation.VolumFormParams, ilPSP.MultidimensionalArray)') |
