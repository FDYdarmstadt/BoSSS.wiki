#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## IInnerEdgeForm Interface
Defines a general _edge term_, i.e. a form  
```math   
a(\vec{U},v) = \int_{\partial K} f(\vec{U}) g(v) n  \mathrm{dS} .  
```  
```csharp
public interface IInnerEdgeForm :
BoSSS.Foundation.IEquationComponent
```

Derived  
&#8627; [IEdgeForm](IEdgeForm.md 'BoSSS.Foundation.IEdgeForm')  
&#8627; [IEdgeform_GradUxGradV](IEdgeform_GradUxGradV.md 'BoSSS.Foundation.IEdgeform_GradUxGradV')  
&#8627; [IEdgeform_GradUxV](IEdgeform_GradUxV.md 'BoSSS.Foundation.IEdgeform_GradUxV')  
&#8627; [IEdgeform_UxGradV](IEdgeform_UxGradV.md 'BoSSS.Foundation.IEdgeform_UxGradV')  
&#8627; [IEdgeForm_UxV](IEdgeForm_UxV.md 'BoSSS.Foundation.IEdgeForm_UxV')  
&#8627; [IEdgeSource_GradV](IEdgeSource_GradV.md 'BoSSS.Foundation.IEdgeSource_GradV')  
&#8627; [IEdgeSource_V](IEdgeSource_V.md 'BoSSS.Foundation.IEdgeSource_V')  
&#8627; [IInnerEdgeform_GradUxGradV](IInnerEdgeform_GradUxGradV.md 'BoSSS.Foundation.IInnerEdgeform_GradUxGradV')  
&#8627; [IInnerEdgeform_GradUxV](IInnerEdgeform_GradUxV.md 'BoSSS.Foundation.IInnerEdgeform_GradUxV')  
&#8627; [IInnerEdgeform_UxGradV](IInnerEdgeform_UxGradV.md 'BoSSS.Foundation.IInnerEdgeform_UxGradV')  
&#8627; [IInnerEdgeform_UxV](IInnerEdgeform_UxV.md 'BoSSS.Foundation.IInnerEdgeform_UxV')  
&#8627; [IInnerEdgeSource_GradV](IInnerEdgeSource_GradV.md 'BoSSS.Foundation.IInnerEdgeSource_GradV')  
&#8627; [IInnerEdgeSource_V](IInnerEdgeSource_V.md 'BoSSS.Foundation.IInnerEdgeSource_V')  
&#8627; [INonlinEdgeForm_GradV](INonlinEdgeForm_GradV.md 'BoSSS.Foundation.INonlinEdgeForm_GradV')  
&#8627; [INonlinEdgeForm_V](INonlinEdgeForm_V.md 'BoSSS.Foundation.INonlinEdgeForm_V')  
&#8627; [INonlinInnerEdgeForm_GradV](INonlinInnerEdgeForm_GradV.md 'BoSSS.Foundation.INonlinInnerEdgeForm_GradV')  
&#8627; [INonlinInnerEdgeForm_V](INonlinInnerEdgeForm_V.md 'BoSSS.Foundation.INonlinInnerEdgeForm_V')  
&#8627; [LinearEdgeFormVectorizer](LinearEdgeFormVectorizer.md 'BoSSS.Foundation.Quadrature.Linear.LinearEdgeFormVectorizer')  
&#8627; [NonlinEdgeFormVectorizer](NonlinEdgeFormVectorizer.md 'BoSSS.Foundation.Quadrature.NonLin.NonlinEdgeFormVectorizer')  

Implements [IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent')  

| Methods | |
| :--- | :--- |
| [InnerEdgeForm(CommonParams, double[], double[], double[,], double[,], double, double, double[], double[])](IInnerEdgeForm_InnerEdgeForm_eKoX3t6o06dWFIuR2otwtA.md 'BoSSS.Foundation.IInnerEdgeForm.InnerEdgeForm(BoSSS.Foundation.CommonParams, double[], double[], double[,], double[,], double, double, double[], double[])') | The form which is integrated over interior edges<br/> |
