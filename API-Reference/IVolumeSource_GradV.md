#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## IVolumeSource_GradV Interface
a linear form of the type  
```math   
   a(v) = \int_{\Gamma_{\mathrm{int}}}   
             \nabla v^T \cdot \vec{f}(\vec{x})  
          \ \mathrm{dV}  
```  
where <em>v</em> denotes the test function (corresponds to co-domain variable).  
```csharp
public interface IVolumeSource_GradV :
BoSSS.Foundation.IVolumeForm,
BoSSS.Foundation.IEquationComponent
```

Derived  
&#8627; [LinearVolumeFormVectorizer](LinearVolumeFormVectorizer.md 'BoSSS.Foundation.Quadrature.Linear.LinearVolumeFormVectorizer')  

Implements [IVolumeForm](IVolumeForm.md 'BoSSS.Foundation.IVolumeForm'), [IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent')  

| Methods | |
| :--- | :--- |
| [Form(VolumFormParams, MultidimensionalArray)](IVolumeSource_GradV_Form_ipY_9uhd6UZD63ufRpXzMw.md 'BoSSS.Foundation.IVolumeSource_GradV.Form(BoSSS.Foundation.VolumFormParams, ilPSP.MultidimensionalArray)') | the values of \f$ \vec{f}(\vec{x}) \f$<br/> |
