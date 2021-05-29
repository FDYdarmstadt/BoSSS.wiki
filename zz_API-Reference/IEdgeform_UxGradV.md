#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## IEdgeform_UxGradV Interface
a bi-linear form of the type  
```math   
   a(U,v) = \sum_{l} \oint_{\Gamma_{\mathrm{int}}}   
             u^\mathrm{in}_l  \vec{f}_{0 \ 0 \ l}(\vec{x}) \cdot \nabla v^\mathrm{in}   
           + u^\mathrm{in}_l  \vec{f}_{0 \ 1 \ l}(\vec{x}) \cdot \nabla v^\mathrm{out}   
           + u^\mathrm{out}_l \vec{f}_{1 \ 0 \ l}(\vec{x}) \cdot \nabla v^\mathrm{in}   
           + u^\mathrm{out}_l \vec{f}_{1 \ 1 \ l}(\vec{x}) \cdot \nabla v^\mathrm{out}   
          \ \mathrm{dS}  
        +  
         \sum_{l} \oint_{\partial \Omega}   
             u^\mathrm{in}_\gamma \vec{f}_{0 \ 0 \ l}(\vec{x}) \cdot \nabla v^\mathrm{in}   
          \ \mathrm{dS}            
```  
where <em>v</em> denotes the test function (corresponds to co-domain variable) and   
\f$ U = (u_0, \ldots, u_{L-1} ) \f$  denotes the trial functions (correspond to domain variable, defined by the   
argument ordering [ArgumentOrdering](IEquationComponent_ArgumentOrdering.md 'BoSSS.Foundation.IEquationComponent.ArgumentOrdering')).  
```csharp
public interface IEdgeform_UxGradV :
BoSSS.Foundation.IEdgeForm,
BoSSS.Foundation.IInnerEdgeForm,
BoSSS.Foundation.IEquationComponent,
BoSSS.Foundation.IBoundaryEdgeForm,
BoSSS.Foundation.IInnerEdgeform_UxGradV,
BoSSS.Foundation.IBoundaryEdgeform_UxGradV
```

Derived  
&#8627; [LinearEdgeFormVectorizer](LinearEdgeFormVectorizer.md 'BoSSS.Foundation.Quadrature.Linear.LinearEdgeFormVectorizer')  

Implements [IEdgeForm](IEdgeForm.md 'BoSSS.Foundation.IEdgeForm'), [IInnerEdgeForm](IInnerEdgeForm.md 'BoSSS.Foundation.IInnerEdgeForm'), [IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent'), [IBoundaryEdgeForm](IBoundaryEdgeForm.md 'BoSSS.Foundation.IBoundaryEdgeForm'), [IInnerEdgeform_UxGradV](IInnerEdgeform_UxGradV.md 'BoSSS.Foundation.IInnerEdgeform_UxGradV'), [IBoundaryEdgeform_UxGradV](IBoundaryEdgeform_UxGradV.md 'BoSSS.Foundation.IBoundaryEdgeform_UxGradV')  
