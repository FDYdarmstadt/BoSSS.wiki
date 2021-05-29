#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## IEdgeForm Interface
Defines a general complete _edge term_ consisting of boundary and internal component, i.e. a form  
```math   
a(\vec{U},v) = \int_{\partial K} f(\vec{U}) g(v) n  \mathrm{dS} .  
```  
```csharp
public interface IEdgeForm :
BoSSS.Foundation.IInnerEdgeForm,
BoSSS.Foundation.IEquationComponent,
BoSSS.Foundation.IBoundaryEdgeForm
```

Derived  
&#8627; [IEdgeform_GradUxGradV](IEdgeform_GradUxGradV.md 'BoSSS.Foundation.IEdgeform_GradUxGradV')  
&#8627; [IEdgeform_GradUxV](IEdgeform_GradUxV.md 'BoSSS.Foundation.IEdgeform_GradUxV')  
&#8627; [IEdgeform_UxGradV](IEdgeform_UxGradV.md 'BoSSS.Foundation.IEdgeform_UxGradV')  
&#8627; [IEdgeForm_UxV](IEdgeForm_UxV.md 'BoSSS.Foundation.IEdgeForm_UxV')  
&#8627; [IEdgeSource_GradV](IEdgeSource_GradV.md 'BoSSS.Foundation.IEdgeSource_GradV')  
&#8627; [IEdgeSource_V](IEdgeSource_V.md 'BoSSS.Foundation.IEdgeSource_V')  
&#8627; [INonlinEdgeForm_GradV](INonlinEdgeForm_GradV.md 'BoSSS.Foundation.INonlinEdgeForm_GradV')  
&#8627; [INonlinEdgeForm_V](INonlinEdgeForm_V.md 'BoSSS.Foundation.INonlinEdgeForm_V')  
&#8627; [LinearEdgeFormVectorizer](LinearEdgeFormVectorizer.md 'BoSSS.Foundation.Quadrature.Linear.LinearEdgeFormVectorizer')  
&#8627; [NonlinEdgeFormVectorizer](NonlinEdgeFormVectorizer.md 'BoSSS.Foundation.Quadrature.NonLin.NonlinEdgeFormVectorizer')  

Implements [IInnerEdgeForm](IInnerEdgeForm.md 'BoSSS.Foundation.IInnerEdgeForm'), [IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent'), [IBoundaryEdgeForm](IBoundaryEdgeForm.md 'BoSSS.Foundation.IBoundaryEdgeForm')  

| Properties | |
| :--- | :--- |
| [BoundaryEdgeTerms](IEdgeForm_BoundaryEdgeTerms.md 'BoSSS.Foundation.IEdgeForm.BoundaryEdgeTerms') | Activation Flags For Boundary Edges<br/>[TermActivationFlags](TermActivationFlags.md 'BoSSS.Foundation.TermActivationFlags') |
| [InnerEdgeTerms](IEdgeForm_InnerEdgeTerms.md 'BoSSS.Foundation.IEdgeForm.InnerEdgeTerms') | Activation Flags for Inner Edges <br/>[TermActivationFlags](TermActivationFlags.md 'BoSSS.Foundation.TermActivationFlags') |
