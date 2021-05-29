#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## IBoundaryEdgeForm Interface
Defines a general _edge term_, i.e. a form  
```math   
a(\vec{U},v) = \int_{\partial K} f(\vec{U}) g(v) n  \mathrm{dS} .  
```  
```csharp
public interface IBoundaryEdgeForm :
BoSSS.Foundation.IEquationComponent
```

Derived  
&#8627; [IBoundaryEdgeform_GradUxGradV](IBoundaryEdgeform_GradUxGradV.md 'BoSSS.Foundation.IBoundaryEdgeform_GradUxGradV')  
&#8627; [IBoundaryEdgeform_GradUxV](IBoundaryEdgeform_GradUxV.md 'BoSSS.Foundation.IBoundaryEdgeform_GradUxV')  
&#8627; [IBoundaryEdgeform_UxGradV](IBoundaryEdgeform_UxGradV.md 'BoSSS.Foundation.IBoundaryEdgeform_UxGradV')  
&#8627; [IBoundaryEdgeform_UxV](IBoundaryEdgeform_UxV.md 'BoSSS.Foundation.IBoundaryEdgeform_UxV')  
&#8627; [IBoundaryEdgeSource_GradV](IBoundaryEdgeSource_GradV.md 'BoSSS.Foundation.IBoundaryEdgeSource_GradV')  
&#8627; [IBoundaryEdgeSource_V](IBoundaryEdgeSource_V.md 'BoSSS.Foundation.IBoundaryEdgeSource_V')  
&#8627; [IEdgeForm](IEdgeForm.md 'BoSSS.Foundation.IEdgeForm')  
&#8627; [IEdgeform_GradUxGradV](IEdgeform_GradUxGradV.md 'BoSSS.Foundation.IEdgeform_GradUxGradV')  
&#8627; [IEdgeform_GradUxV](IEdgeform_GradUxV.md 'BoSSS.Foundation.IEdgeform_GradUxV')  
&#8627; [IEdgeform_UxGradV](IEdgeform_UxGradV.md 'BoSSS.Foundation.IEdgeform_UxGradV')  
&#8627; [IEdgeForm_UxV](IEdgeForm_UxV.md 'BoSSS.Foundation.IEdgeForm_UxV')  
&#8627; [IEdgeSource_GradV](IEdgeSource_GradV.md 'BoSSS.Foundation.IEdgeSource_GradV')  
&#8627; [IEdgeSource_V](IEdgeSource_V.md 'BoSSS.Foundation.IEdgeSource_V')  
&#8627; [INonlinBoundaryEdgeForm_GradV](INonlinBoundaryEdgeForm_GradV.md 'BoSSS.Foundation.INonlinBoundaryEdgeForm_GradV')  
&#8627; [INonlinBoundaryEdgeForm_V](INonlinBoundaryEdgeForm_V.md 'BoSSS.Foundation.INonlinBoundaryEdgeForm_V')  
&#8627; [INonlinEdgeForm_GradV](INonlinEdgeForm_GradV.md 'BoSSS.Foundation.INonlinEdgeForm_GradV')  
&#8627; [INonlinEdgeForm_V](INonlinEdgeForm_V.md 'BoSSS.Foundation.INonlinEdgeForm_V')  
&#8627; [LinearEdgeFormVectorizer](LinearEdgeFormVectorizer.md 'BoSSS.Foundation.Quadrature.Linear.LinearEdgeFormVectorizer')  
&#8627; [NonlinEdgeFormVectorizer](NonlinEdgeFormVectorizer.md 'BoSSS.Foundation.Quadrature.NonLin.NonlinEdgeFormVectorizer')  

Implements [IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent')  

| Methods | |
| :--- | :--- |
| [BoundaryEdgeForm(CommonParamsBnd, double[], double[,], double, double[])](IBoundaryEdgeForm_BoundaryEdgeForm_JPKUZfkgnYUgThzcw2U8KA.md 'BoSSS.Foundation.IBoundaryEdgeForm.BoundaryEdgeForm(BoSSS.Foundation.CommonParamsBnd, double[], double[,], double, double[])') | The form which is integrated over boundary edges.<br/> |
