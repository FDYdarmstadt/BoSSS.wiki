#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## IEdgeForm_UxV Interface
a bi-linear form of the type  
```math   
   a(U,v) = \sum_{l} \oint_{\Gamma_{\mathrm{int}}}   
             u^\mathrm{in}_l  {f}_{0 \ 0 \ l}(\vec{x}) v^\mathrm{in}   
           + u^\mathrm{in}_l  {f}_{0 \ 1 \ l}(\vec{x}) v^\mathrm{out}   
           + u^\mathrm{out}_l {f}_{1 \ 0 \ l}(\vec{x}) v^\mathrm{in}   
           + u^\mathrm{out}_l {f}_{1 \ 1 \ l}(\vec{x}) v^\mathrm{out}   
          \ \mathrm{dS}  
        +  
         \sum_{l} \oint_{\partial \Omega}   
             u^\mathrm{in}_\gamma {f}_{0 \ 0 \ l}(\vec{x}) v^\mathrm{in}   
          \ \mathrm{dS}            
```  
where <em>v</em> denotes the test function (corresponds to co-domain variable) and   
\f$ U = (u_0, \ldots, u_{L-1} ) \f$  denotes the trial functions (correspond to domain variable, defined by the   
argument ordering [ArgumentOrdering](IEquationComponent_ArgumentOrdering.md 'BoSSS.Foundation.IEquationComponent.ArgumentOrdering')).  
```csharp
public interface IEdgeForm_UxV :
BoSSS.Foundation.IInnerEdgeform_UxV,
BoSSS.Foundation.IInnerEdgeForm,
BoSSS.Foundation.IEquationComponent,
BoSSS.Foundation.IBoundaryEdgeform_UxV,
BoSSS.Foundation.IBoundaryEdgeForm,
BoSSS.Foundation.IEdgeForm
```

Derived  
&#8627; [LinearEdgeFormVectorizer](LinearEdgeFormVectorizer.md 'BoSSS.Foundation.Quadrature.Linear.LinearEdgeFormVectorizer')  

Implements [IInnerEdgeform_UxV](IInnerEdgeform_UxV.md 'BoSSS.Foundation.IInnerEdgeform_UxV'), [IInnerEdgeForm](IInnerEdgeForm.md 'BoSSS.Foundation.IInnerEdgeForm'), [IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent'), [IBoundaryEdgeform_UxV](IBoundaryEdgeform_UxV.md 'BoSSS.Foundation.IBoundaryEdgeform_UxV'), [IBoundaryEdgeForm](IBoundaryEdgeForm.md 'BoSSS.Foundation.IBoundaryEdgeForm'), [IEdgeForm](IEdgeForm.md 'BoSSS.Foundation.IEdgeForm')  
