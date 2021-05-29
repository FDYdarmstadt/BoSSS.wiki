#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## IEdgeSource_GradV Interface
a linear form of the type  
```math   
   a(v) = \oint_{\Gamma_{\mathrm{int}}}   
                    \vec{f}_{0}(\vec{x}) \cdot \nabla v^\mathrm{in}   
                  + \vec{f}_{1}(\vec{x}) \cdot \nabla v^\mathrm{out} \ \mathrm{dS}  
          + \oint_{\partial \Omega} \vec{f}_{0}(\vec{x}) \cdot \nabla v^\mathrm{in} \ \mathrm{dS}  
```  
where <em>v</em> denotes the test function.  
```csharp
public interface IEdgeSource_GradV :
BoSSS.Foundation.IEdgeForm,
BoSSS.Foundation.IInnerEdgeForm,
BoSSS.Foundation.IEquationComponent,
BoSSS.Foundation.IBoundaryEdgeForm,
BoSSS.Foundation.IInnerEdgeSource_GradV,
BoSSS.Foundation.IBoundaryEdgeSource_GradV
```

Derived  
&#8627; [LinearEdgeFormVectorizer](LinearEdgeFormVectorizer.md 'BoSSS.Foundation.Quadrature.Linear.LinearEdgeFormVectorizer')  

Implements [IEdgeForm](IEdgeForm.md 'BoSSS.Foundation.IEdgeForm'), [IInnerEdgeForm](IInnerEdgeForm.md 'BoSSS.Foundation.IInnerEdgeForm'), [IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent'), [IBoundaryEdgeForm](IBoundaryEdgeForm.md 'BoSSS.Foundation.IBoundaryEdgeForm'), [IInnerEdgeSource_GradV](IInnerEdgeSource_GradV.md 'BoSSS.Foundation.IInnerEdgeSource_GradV'), [IBoundaryEdgeSource_GradV](IBoundaryEdgeSource_GradV.md 'BoSSS.Foundation.IBoundaryEdgeSource_GradV')  
