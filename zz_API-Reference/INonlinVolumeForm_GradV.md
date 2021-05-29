#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## INonlinVolumeForm_GradV Interface
a non-linear form of the type  
```math   
   a(U,v) = \int_{\Gamma_{\mathrm{int}}}   
             \nabla v^T \cdot \vec{f}(\vec{x},U,\nabla U)  
            \ \mathrm{dV}  
```  
where <em>v</em> denotes the test function (corresponds to co-domain variable) and   
\f$ U = (u_0, \ldots, u_{L-1} ) \f$  denotes the trial functions (correspond to domain variable, defined by the   
argument ordering [ArgumentOrdering](IEquationComponent_ArgumentOrdering.md 'BoSSS.Foundation.IEquationComponent.ArgumentOrdering')).  
```csharp
public interface INonlinVolumeForm_GradV :
BoSSS.Foundation.IVolumeForm,
BoSSS.Foundation.IEquationComponent
```

Derived  
&#8627; [NonlinVolumeFormVectorizer](NonlinVolumeFormVectorizer.md 'BoSSS.Foundation.Quadrature.NonLin.NonlinVolumeFormVectorizer')  

Implements [IVolumeForm](IVolumeForm.md 'BoSSS.Foundation.IVolumeForm'), [IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent')  

| Methods | |
| :--- | :--- |
| [Form(VolumFormParams, MultidimensionalArray[], MultidimensionalArray[], MultidimensionalArray)](INonlinVolumeForm_GradV_Form_o4UkS2f5JquAs791DOsFyA.md 'BoSSS.Foundation.INonlinVolumeForm_GradV.Form(BoSSS.Foundation.VolumFormParams, ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray)') | the values of \f$ \vec{f}(\vec{x},U,\nabla U) \f$ <br/> |
