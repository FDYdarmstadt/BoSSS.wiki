#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## INonlinVolumeForm_V Interface
a non-linear form of the type  
```math   
   a(U,v) = \int_{\Gamma_{\mathrm{int}}}   
             u_l  {f}(\vec{x},U) v  
            \ \mathrm{dV}  
```  
where <em>v</em> denotes the test function (corresponds to co-domain variable) and   
\f$ U = (u_0, \ldots, u_{L-1} ) \f$ denotes the trial functions (correspond to domain variable, defined by the   
argument ordering [ArgumentOrdering](IEquationComponent_ArgumentOrdering.md 'BoSSS.Foundation.IEquationComponent.ArgumentOrdering')).  
```csharp
public interface INonlinVolumeForm_V :
BoSSS.Foundation.IVolumeForm,
BoSSS.Foundation.IEquationComponent
```

Derived  
&#8627; [NonlinVolumeFormVectorizer](NonlinVolumeFormVectorizer.md 'BoSSS.Foundation.Quadrature.NonLin.NonlinVolumeFormVectorizer')  

Implements [IVolumeForm](IVolumeForm.md 'BoSSS.Foundation.IVolumeForm'), [IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent')  

| Methods | |
| :--- | :--- |
| [Form(VolumFormParams, MultidimensionalArray[], MultidimensionalArray[], MultidimensionalArray)](INonlinVolumeForm_V_Form_G97+FIc0aWmRe42Cr38zUg.md 'BoSSS.Foundation.INonlinVolumeForm_V.Form(BoSSS.Foundation.VolumFormParams, ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray)') | the function \f$ {f}(\vec{x},U,\nabla U) \f$<br/> |
