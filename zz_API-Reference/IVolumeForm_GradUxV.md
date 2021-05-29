#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## IVolumeForm_GradUxV Interface
a bi-linear form of the type  
```math   
   a(U,v) = \sum_{l} \int_{\Gamma_{\mathrm{int}}}   
              v \vec{f}_{l}(\vec{x}) \cdot \nabla u_l  
          \ \mathrm{dV}  
```.  
where <em>v</em> denotes the test function (corresponds to co-domain variable) and   
\f$ U = (u_0, \ldots, u_{L-1} ) \f$ denotes the trial functions (correspond to domain variable, defined by the   
argument ordering [ArgumentOrdering](IEquationComponent_ArgumentOrdering.md 'BoSSS.Foundation.IEquationComponent.ArgumentOrdering')).  
```csharp
public interface IVolumeForm_GradUxV :
BoSSS.Foundation.IVolumeForm,
BoSSS.Foundation.IEquationComponent
```

Derived  
&#8627; [LinearVolumeFormVectorizer](LinearVolumeFormVectorizer.md 'BoSSS.Foundation.Quadrature.Linear.LinearVolumeFormVectorizer')  

Implements [IVolumeForm](IVolumeForm.md 'BoSSS.Foundation.IVolumeForm'), [IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent')  

| Methods | |
| :--- | :--- |
| [Form(VolumFormParams, MultidimensionalArray)](IVolumeForm_GradUxV_Form_rjkBln6i2BcjSa9ZH8BxyA.md 'BoSSS.Foundation.IVolumeForm_GradUxV.Form(BoSSS.Foundation.VolumFormParams, ilPSP.MultidimensionalArray)') | the values of \f$ \vec{f}_{l}(\vec{x}) \f$<br/> |
