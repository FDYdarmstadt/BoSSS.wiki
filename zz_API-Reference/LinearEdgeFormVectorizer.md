#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature.Linear](BoSSS_Foundation_Quadrature_Linear.md 'BoSSS.Foundation.Quadrature.Linear')
## LinearEdgeFormVectorizer Class
```csharp
internal class LinearEdgeFormVectorizer :
BoSSS.Foundation.IEdgeform_GradUxV,
BoSSS.Foundation.IEdgeForm,
BoSSS.Foundation.IInnerEdgeForm,
BoSSS.Foundation.IEquationComponent,
BoSSS.Foundation.IBoundaryEdgeForm,
BoSSS.Foundation.IInnerEdgeform_GradUxV,
BoSSS.Foundation.IBoundaryEdgeform_GradUxV,
BoSSS.Foundation.IEdgeform_UxGradV,
BoSSS.Foundation.IInnerEdgeform_UxGradV,
BoSSS.Foundation.IBoundaryEdgeform_UxGradV,
BoSSS.Foundation.IEdgeSource_V,
BoSSS.Foundation.IInnerEdgeSource_V,
BoSSS.Foundation.IBoundaryEdgeSource_V,
BoSSS.Foundation.IEdgeSource_GradV,
BoSSS.Foundation.IInnerEdgeSource_GradV,
BoSSS.Foundation.IBoundaryEdgeSource_GradV,
BoSSS.Foundation.IEdgeForm_UxV,
BoSSS.Foundation.IInnerEdgeform_UxV,
BoSSS.Foundation.IBoundaryEdgeform_UxV,
BoSSS.Foundation.IEdgeform_GradUxGradV,
BoSSS.Foundation.IInnerEdgeform_GradUxGradV,
BoSSS.Foundation.IBoundaryEdgeform_GradUxGradV
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; LinearEdgeFormVectorizer  

Implements [IEdgeform_GradUxV](IEdgeform_GradUxV.md 'BoSSS.Foundation.IEdgeform_GradUxV'), [IEdgeForm](IEdgeForm.md 'BoSSS.Foundation.IEdgeForm'), [IInnerEdgeForm](IInnerEdgeForm.md 'BoSSS.Foundation.IInnerEdgeForm'), [IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent'), [IBoundaryEdgeForm](IBoundaryEdgeForm.md 'BoSSS.Foundation.IBoundaryEdgeForm'), [IInnerEdgeform_GradUxV](IInnerEdgeform_GradUxV.md 'BoSSS.Foundation.IInnerEdgeform_GradUxV'), [IBoundaryEdgeform_GradUxV](IBoundaryEdgeform_GradUxV.md 'BoSSS.Foundation.IBoundaryEdgeform_GradUxV'), [IEdgeform_UxGradV](IEdgeform_UxGradV.md 'BoSSS.Foundation.IEdgeform_UxGradV'), [IInnerEdgeform_UxGradV](IInnerEdgeform_UxGradV.md 'BoSSS.Foundation.IInnerEdgeform_UxGradV'), [IBoundaryEdgeform_UxGradV](IBoundaryEdgeform_UxGradV.md 'BoSSS.Foundation.IBoundaryEdgeform_UxGradV'), [IEdgeSource_V](IEdgeSource_V.md 'BoSSS.Foundation.IEdgeSource_V'), [IInnerEdgeSource_V](IInnerEdgeSource_V.md 'BoSSS.Foundation.IInnerEdgeSource_V'), [IBoundaryEdgeSource_V](IBoundaryEdgeSource_V.md 'BoSSS.Foundation.IBoundaryEdgeSource_V'), [IEdgeSource_GradV](IEdgeSource_GradV.md 'BoSSS.Foundation.IEdgeSource_GradV'), [IInnerEdgeSource_GradV](IInnerEdgeSource_GradV.md 'BoSSS.Foundation.IInnerEdgeSource_GradV'), [IBoundaryEdgeSource_GradV](IBoundaryEdgeSource_GradV.md 'BoSSS.Foundation.IBoundaryEdgeSource_GradV'), [IEdgeForm_UxV](IEdgeForm_UxV.md 'BoSSS.Foundation.IEdgeForm_UxV'), [IInnerEdgeform_UxV](IInnerEdgeform_UxV.md 'BoSSS.Foundation.IInnerEdgeform_UxV'), [IBoundaryEdgeform_UxV](IBoundaryEdgeform_UxV.md 'BoSSS.Foundation.IBoundaryEdgeform_UxV'), [IEdgeform_GradUxGradV](IEdgeform_GradUxGradV.md 'BoSSS.Foundation.IEdgeform_GradUxGradV'), [IInnerEdgeform_GradUxGradV](IInnerEdgeform_GradUxGradV.md 'BoSSS.Foundation.IInnerEdgeform_GradUxGradV'), [IBoundaryEdgeform_GradUxGradV](IBoundaryEdgeform_GradUxGradV.md 'BoSSS.Foundation.IBoundaryEdgeform_GradUxGradV')  

| Properties | |
| :--- | :--- |
| [ArgumentOrdering](LinearEdgeFormVectorizer_ArgumentOrdering.md 'BoSSS.Foundation.Quadrature.Linear.LinearEdgeFormVectorizer.ArgumentOrdering') | ordering of argument variables<br/> |
| [ParameterOrdering](LinearEdgeFormVectorizer_ParameterOrdering.md 'BoSSS.Foundation.Quadrature.Linear.LinearEdgeFormVectorizer.ParameterOrdering') | ordering of parameter variables<br/> |

| Methods | |
| :--- | :--- |
| [ToString()](LinearEdgeFormVectorizer_ToString().md 'BoSSS.Foundation.Quadrature.Linear.LinearEdgeFormVectorizer.ToString()') | Returns name of nested form.<br/> |

| Explicit Interface Implementations | |
| :--- | :--- |
| [BoSSS.Foundation.IBoundaryEdgeform_GradUxV.BoundaryEdge_GradUxV(EdgeFormParams, MultidimensionalArray)](LinearEdgeFormVectorizer_BoSSS_Foundation_IBoundaryEdgeform_GradUxV_BoundaryEdge_GradUxV_J7oUTe5+uTjSa2M6HE50Bg.md 'BoSSS.Foundation.Quadrature.Linear.LinearEdgeFormVectorizer.BoSSS.Foundation.IBoundaryEdgeform_GradUxV.BoundaryEdge_GradUxV(BoSSS.Foundation.EdgeFormParams, ilPSP.MultidimensionalArray)') | see [BoundaryEdge_GradUxV(EdgeFormParams, MultidimensionalArray)](IBoundaryEdgeform_GradUxV_BoundaryEdge_GradUxV_IIhZOrOl7VTiklNWEd9cbg.md 'BoSSS.Foundation.IBoundaryEdgeform_GradUxV.BoundaryEdge_GradUxV(BoSSS.Foundation.EdgeFormParams, ilPSP.MultidimensionalArray)') |
| [BoSSS.Foundation.IBoundaryEdgeform_UxGradV.BoundaryEdge_UxGradV(EdgeFormParams, MultidimensionalArray)](LinearEdgeFormVectorizer_BoSSS_Foundation_IBoundaryEdgeform_UxGradV_BoundaryEdge_UxGradV_f0gEWEiskPGLmcv+nkpv5Q.md 'BoSSS.Foundation.Quadrature.Linear.LinearEdgeFormVectorizer.BoSSS.Foundation.IBoundaryEdgeform_UxGradV.BoundaryEdge_UxGradV(BoSSS.Foundation.EdgeFormParams, ilPSP.MultidimensionalArray)') | see [BoundaryEdge_UxGradV(EdgeFormParams, MultidimensionalArray)](IBoundaryEdgeform_UxGradV_BoundaryEdge_UxGradV_i1AL3HuxrYFOZK4MAby3kg.md 'BoSSS.Foundation.IBoundaryEdgeform_UxGradV.BoundaryEdge_UxGradV(BoSSS.Foundation.EdgeFormParams, ilPSP.MultidimensionalArray)') |
| [BoSSS.Foundation.IBoundaryEdgeform_UxV.BoundaryEdge_UxV(EdgeFormParams, MultidimensionalArray)](LinearEdgeFormVectorizer_BoSSS_Foundation_IBoundaryEdgeform_UxV_BoundaryEdge_UxV_G5FA8ijOsP0QbN2HcPgm8g.md 'BoSSS.Foundation.Quadrature.Linear.LinearEdgeFormVectorizer.BoSSS.Foundation.IBoundaryEdgeform_UxV.BoundaryEdge_UxV(BoSSS.Foundation.EdgeFormParams, ilPSP.MultidimensionalArray)') | see [IEdgeForm_UxV.BoundaryEdge](https://docs.microsoft.com/en-us/dotnet/api/IEdgeForm_UxV.BoundaryEdge 'IEdgeForm_UxV.BoundaryEdge') |
| [BoSSS.Foundation.IBoundaryEdgeSource_GradV.BoundaryEdge_GradV(EdgeFormParams, MultidimensionalArray)](LinearEdgeFormVectorizer_BoSSS_Foundation_IBoundaryEdgeSource_GradV_BoundaryEdge_GradV_yh0RzQM6p9wc8o0rKAU6pg.md 'BoSSS.Foundation.Quadrature.Linear.LinearEdgeFormVectorizer.BoSSS.Foundation.IBoundaryEdgeSource_GradV.BoundaryEdge_GradV(BoSSS.Foundation.EdgeFormParams, ilPSP.MultidimensionalArray)') | see [IEdgeSource_GradV.BoundaryEdge](https://docs.microsoft.com/en-us/dotnet/api/IEdgeSource_GradV.BoundaryEdge 'IEdgeSource_GradV.BoundaryEdge') |
| [BoSSS.Foundation.IBoundaryEdgeSource_V.BoundaryEdge_V(EdgeFormParams, MultidimensionalArray)](LinearEdgeFormVectorizer_BoSSS_Foundation_IBoundaryEdgeSource_V_BoundaryEdge_V_C+7T6m9FG85qyKOqKWXjVA.md 'BoSSS.Foundation.Quadrature.Linear.LinearEdgeFormVectorizer.BoSSS.Foundation.IBoundaryEdgeSource_V.BoundaryEdge_V(BoSSS.Foundation.EdgeFormParams, ilPSP.MultidimensionalArray)') | see [IEdgeSource_V.BoundaryEdge](https://docs.microsoft.com/en-us/dotnet/api/IEdgeSource_V.BoundaryEdge 'IEdgeSource_V.BoundaryEdge') |
| [BoSSS.Foundation.IInnerEdgeform_GradUxV.InternalEdge_GradUxV(EdgeFormParams, MultidimensionalArray)](LinearEdgeFormVectorizer_BoSSS_Foundation_IInnerEdgeform_GradUxV_InternalEdge_GradUxV_Vzb+rvG5I5iPXaR4kLuZoA.md 'BoSSS.Foundation.Quadrature.Linear.LinearEdgeFormVectorizer.BoSSS.Foundation.IInnerEdgeform_GradUxV.InternalEdge_GradUxV(BoSSS.Foundation.EdgeFormParams, ilPSP.MultidimensionalArray)') | see [IEdgeform_GradUxV.InternalEdge](https://docs.microsoft.com/en-us/dotnet/api/IEdgeform_GradUxV.InternalEdge 'IEdgeform_GradUxV.InternalEdge') |
| [BoSSS.Foundation.IInnerEdgeform_UxGradV.InternalEdge_UxGradV(EdgeFormParams, MultidimensionalArray)](LinearEdgeFormVectorizer_BoSSS_Foundation_IInnerEdgeform_UxGradV_InternalEdge_UxGradV_nzHZhcd6U7RLlAAvuSNEjA.md 'BoSSS.Foundation.Quadrature.Linear.LinearEdgeFormVectorizer.BoSSS.Foundation.IInnerEdgeform_UxGradV.InternalEdge_UxGradV(BoSSS.Foundation.EdgeFormParams, ilPSP.MultidimensionalArray)') | see [InternalEdge_UxGradV(EdgeFormParams, MultidimensionalArray)](IInnerEdgeform_UxGradV_InternalEdge_UxGradV_0jbBAyGGcgO38XJRqZehTg.md 'BoSSS.Foundation.IInnerEdgeform_UxGradV.InternalEdge_UxGradV(BoSSS.Foundation.EdgeFormParams, ilPSP.MultidimensionalArray)') |
| [BoSSS.Foundation.IInnerEdgeform_UxV.InternalEdge_UxV(EdgeFormParams, MultidimensionalArray)](LinearEdgeFormVectorizer_BoSSS_Foundation_IInnerEdgeform_UxV_InternalEdge_UxV_r53jeJ2iiklCvTb5RKUHag.md 'BoSSS.Foundation.Quadrature.Linear.LinearEdgeFormVectorizer.BoSSS.Foundation.IInnerEdgeform_UxV.InternalEdge_UxV(BoSSS.Foundation.EdgeFormParams, ilPSP.MultidimensionalArray)') | see [IEdgeForm_UxV.InternalEdge](https://docs.microsoft.com/en-us/dotnet/api/IEdgeForm_UxV.InternalEdge 'IEdgeForm_UxV.InternalEdge') |
| [BoSSS.Foundation.IInnerEdgeSource_GradV.InternalEdge_GradV(EdgeFormParams, MultidimensionalArray)](LinearEdgeFormVectorizer_BoSSS_Foundation_IInnerEdgeSource_GradV_InternalEdge_GradV_MH5ihacPwCv24MVbwRAkSQ.md 'BoSSS.Foundation.Quadrature.Linear.LinearEdgeFormVectorizer.BoSSS.Foundation.IInnerEdgeSource_GradV.InternalEdge_GradV(BoSSS.Foundation.EdgeFormParams, ilPSP.MultidimensionalArray)') | see [IEdgeSource_GradV.InternalEdge](https://docs.microsoft.com/en-us/dotnet/api/IEdgeSource_GradV.InternalEdge 'IEdgeSource_GradV.InternalEdge') |
| [BoSSS.Foundation.IInnerEdgeSource_V.InternalEdge_V(EdgeFormParams, MultidimensionalArray)](LinearEdgeFormVectorizer_BoSSS_Foundation_IInnerEdgeSource_V_InternalEdge_V_WGxT0oGMttVAwVEV7ybLDQ.md 'BoSSS.Foundation.Quadrature.Linear.LinearEdgeFormVectorizer.BoSSS.Foundation.IInnerEdgeSource_V.InternalEdge_V(BoSSS.Foundation.EdgeFormParams, ilPSP.MultidimensionalArray)') | see [IEdgeSource_V.InternalEdge](https://docs.microsoft.com/en-us/dotnet/api/IEdgeSource_V.InternalEdge 'IEdgeSource_V.InternalEdge') |
