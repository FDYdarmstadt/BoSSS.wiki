#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## IVolumeForm_UxGradV Interface
a bi-linear form of the type  
```math   
   a(U,v) = \sum_{l} \int_{\Gamma_{\mathrm{int}}}   
              \nabla v \cdot \vec{f}_{l}(\vec{x}) u_l  
          \ \mathrm{dV}  
```.  
where <em>v</em> denotes the test function (corresponds to co-domain variable) and   
\f$ U = (u_0, \ldots, u_{L-1} ) \f$ denotes the trial functions (correspond to domain variable, defined by the   
argument ordering [ArgumentOrdering](IEquationComponent_ArgumentOrdering.md 'BoSSS.Foundation.IEquationComponent.ArgumentOrdering')).  
```csharp
public interface IVolumeForm_UxGradV :
BoSSS.Foundation.IVolumeForm,
BoSSS.Foundation.IEquationComponent
```

Derived  
&#8627; [LinearVolumeFormVectorizer](LinearVolumeFormVectorizer.md 'BoSSS.Foundation.Quadrature.Linear.LinearVolumeFormVectorizer')  

Implements [IVolumeForm](IVolumeForm.md 'BoSSS.Foundation.IVolumeForm'), [IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent')  

| Methods | |
| :--- | :--- |
| [Form(VolumFormParams, MultidimensionalArray)](IVolumeForm_UxGradV_Form__0_iOUhXs3E1mu1yzdm3Jw.md 'BoSSS.Foundation.IVolumeForm_UxGradV.Form(BoSSS.Foundation.VolumFormParams, ilPSP.MultidimensionalArray)') | the values of \f$ \vec{f}_{l}(\vec{x}) \f$<br/> |
