#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## IVolumeSource_V Interface
a linear form of the type  
```math   
   a(v) = \int_{\Gamma_{\mathrm{int}}}   
             v \ f(\vec{x})  
          \ \mathrm{dV}  
```  
where <em>v</em> denotes the test function (corresponds to co-domain variable).  
```csharp
public interface IVolumeSource_V :
BoSSS.Foundation.IVolumeForm,
BoSSS.Foundation.IEquationComponent
```

Derived  
&#8627; [LinearVolumeFormVectorizer](LinearVolumeFormVectorizer.md 'BoSSS.Foundation.Quadrature.Linear.LinearVolumeFormVectorizer')  

Implements [IVolumeForm](IVolumeForm.md 'BoSSS.Foundation.IVolumeForm'), [IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent')  

| Methods | |
| :--- | :--- |
| [Form(VolumFormParams, MultidimensionalArray)](IVolumeSource_V_Form_EE6fYvGCaQ00NWpTlc+m6A.md 'BoSSS.Foundation.IVolumeSource_V.Form(BoSSS.Foundation.VolumFormParams, ilPSP.MultidimensionalArray)') | the values of \f$ f(\vec{x}) \f$<br/> |
