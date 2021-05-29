#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## IVolumeForm_UxV Interface
a bi-linear form of the type  
```math   
   a(U,v) = \sum_{l} \int_{\Gamma_{\mathrm{int}}}   
             u_l  {f}_{l}(\vec{x}) v  
          \ \mathrm{dV}  
```.  
where <em>v</em> denotes the test function (corresponds to co-domain variable) and   
\f$ U = (u_0, \ldots, u_{L-1} ) \f$ denotes the trial functions (correspond to domain variable, defined by the   
argument ordering [ArgumentOrdering](IEquationComponent_ArgumentOrdering.md 'BoSSS.Foundation.IEquationComponent.ArgumentOrdering')).  
```csharp
public interface IVolumeForm_UxV :
BoSSS.Foundation.IVolumeForm,
BoSSS.Foundation.IEquationComponent
```

Derived  
&#8627; [LinearVolumeFormVectorizer](LinearVolumeFormVectorizer.md 'BoSSS.Foundation.Quadrature.Linear.LinearVolumeFormVectorizer')  

Implements [IVolumeForm](IVolumeForm.md 'BoSSS.Foundation.IVolumeForm'), [IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent')  

| Methods | |
| :--- | :--- |
| [Form(VolumFormParams, MultidimensionalArray)](IVolumeForm_UxV_Form_i0+r+Zw+mfsVrsdKqIFKSA.md 'BoSSS.Foundation.IVolumeForm_UxV.Form(BoSSS.Foundation.VolumFormParams, ilPSP.MultidimensionalArray)') | the values of \f$ {f}_{l}(\vec{x}) \f$<br/> |
