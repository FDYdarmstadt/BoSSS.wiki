#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## INonlinEdgeForm_V Interface
a form of the type  
```math   
   a(U,v) = \oint_{\Gamma_{\mathrm{int}}}   
             {f}^\mathrm{in} (\vec{x}, U^\mathrm{in}, U^\mathrm{out}, \nabla U^\mathrm{in}, \nabla U^\mathrm{out}) v^\mathrm{in}   
           + {f}^\mathrm{out}(\vec{x}, U^\mathrm{in}, U^\mathrm{out}, \nabla U^\mathrm{in}, \nabla U^\mathrm{out}) v^\mathrm{out}   
          \ \mathrm{dS}  
        +  
         \oint_{\partial \Omega}   
             {f}_{0}(\vec{x}, U^\mathrm{in}, \nabla U^\mathrm{in}) v^\mathrm{in}   
          \ \mathrm{dS}            
```  
where <em>v</em> denotes the test function (corresponds to co-domain variable) and   
$` U = (u_0, \ldots, u_{L-1} ) `$  denotes the trial functions (correspond to domain variable, defined by the   
argument ordering [ArgumentOrdering](IEquationComponent_ArgumentOrdering.md 'BoSSS.Foundation.IEquationComponent.ArgumentOrdering')).  
```csharp
public interface INonlinEdgeForm_V :
BoSSS.Foundation.IEdgeForm,
BoSSS.Foundation.IInnerEdgeForm,
BoSSS.Foundation.IEquationComponent,
BoSSS.Foundation.IBoundaryEdgeForm,
BoSSS.Foundation.INonlinInnerEdgeForm_V,
BoSSS.Foundation.INonlinBoundaryEdgeForm_V
```

Derived  
&#8627; [NonlinEdgeFormVectorizer](NonlinEdgeFormVectorizer.md 'BoSSS.Foundation.Quadrature.NonLin.NonlinEdgeFormVectorizer')  

Implements [IEdgeForm](IEdgeForm.md 'BoSSS.Foundation.IEdgeForm'), [IInnerEdgeForm](IInnerEdgeForm.md 'BoSSS.Foundation.IInnerEdgeForm'), [IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent'), [IBoundaryEdgeForm](IBoundaryEdgeForm.md 'BoSSS.Foundation.IBoundaryEdgeForm'), [INonlinInnerEdgeForm_V](INonlinInnerEdgeForm_V.md 'BoSSS.Foundation.INonlinInnerEdgeForm_V'), [INonlinBoundaryEdgeForm_V](INonlinBoundaryEdgeForm_V.md 'BoSSS.Foundation.INonlinBoundaryEdgeForm_V')  
