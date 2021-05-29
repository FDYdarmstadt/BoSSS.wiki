#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## IVolumeForm Interface
defines a volume term.  
```math   
a(\vec{U},v) = \int_{\Omega} f(\vec{U}) g(v)   \mathrm{dX}  
```  
```csharp
public interface IVolumeForm :
BoSSS.Foundation.IEquationComponent
```

Derived  
&#8627; [INonlinVolumeForm_GradV](INonlinVolumeForm_GradV.md 'BoSSS.Foundation.INonlinVolumeForm_GradV')  
&#8627; [INonlinVolumeForm_V](INonlinVolumeForm_V.md 'BoSSS.Foundation.INonlinVolumeForm_V')  
&#8627; [IVolumeForm_GradUxGradV](IVolumeForm_GradUxGradV.md 'BoSSS.Foundation.IVolumeForm_GradUxGradV')  
&#8627; [IVolumeForm_GradUxV](IVolumeForm_GradUxV.md 'BoSSS.Foundation.IVolumeForm_GradUxV')  
&#8627; [IVolumeForm_UxGradV](IVolumeForm_UxGradV.md 'BoSSS.Foundation.IVolumeForm_UxGradV')  
&#8627; [IVolumeForm_UxV](IVolumeForm_UxV.md 'BoSSS.Foundation.IVolumeForm_UxV')  
&#8627; [IVolumeSource_GradV](IVolumeSource_GradV.md 'BoSSS.Foundation.IVolumeSource_GradV')  
&#8627; [IVolumeSource_V](IVolumeSource_V.md 'BoSSS.Foundation.IVolumeSource_V')  
&#8627; [LinearVolumeFormVectorizer](LinearVolumeFormVectorizer.md 'BoSSS.Foundation.Quadrature.Linear.LinearVolumeFormVectorizer')  
&#8627; [NonlinVolumeFormVectorizer](NonlinVolumeFormVectorizer.md 'BoSSS.Foundation.Quadrature.NonLin.NonlinVolumeFormVectorizer')  

Implements [IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent')  

| Properties | |
| :--- | :--- |
| [VolTerms](IVolumeForm_VolTerms.md 'BoSSS.Foundation.IVolumeForm.VolTerms') | [TermActivationFlags](TermActivationFlags.md 'BoSSS.Foundation.TermActivationFlags') |

| Methods | |
| :--- | :--- |
| [VolumeForm(CommonParamsVol, double[], double[,], double, double[])](IVolumeForm_VolumeForm_ynaAIEn2dcifi+dAUmmy8A.md 'BoSSS.Foundation.IVolumeForm.VolumeForm(BoSSS.Foundation.CommonParamsVol, double[], double[,], double, double[])') | bilinear form on volume integrals.<br/> |
