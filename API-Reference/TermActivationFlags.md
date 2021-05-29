#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## TermActivationFlags Enum
These Flags Control, whether Certain Terms are evaluated during quadrature of the Forms  
Multiple Flags can be Defined by using "bitwise and" i.e. "|".  
E.g.  
TermActivationFlags.UxV | TermActivationFlags.GradUxV | TermActivationFlags.UxGradV  
```csharp
public enum TermActivationFlags

```
#### Fields
<a name='BoSSS_Foundation_TermActivationFlags_AllOn'></a>
`AllOn` 255  
All flags are activated  
  
<a name='BoSSS_Foundation_TermActivationFlags_GradUxGradV'></a>
`GradUxGradV` 8  
Gradient of TrialFunction x Gradient of TestFunction  
  
<a name='BoSSS_Foundation_TermActivationFlags_GradUxV'></a>
`GradUxV` 2  
Gradient of TrialFunction x TestFunction  
  
<a name='BoSSS_Foundation_TermActivationFlags_GradV'></a>
`GradV` 32  
Gradient of TestFunction Only  
This is required e.g. for SourceTerms and BoundaryValues  
  
<a name='BoSSS_Foundation_TermActivationFlags_None'></a>
`None` 0  
Don't evaluate Anything  
  
<a name='BoSSS_Foundation_TermActivationFlags_UxGradV'></a>
`UxGradV` 4  
TrialFunction Gradient of TestFunction  
  
<a name='BoSSS_Foundation_TermActivationFlags_UxV'></a>
`UxV` 1  
Trial- x TestFunction  
  
<a name='BoSSS_Foundation_TermActivationFlags_V'></a>
`V` 16  
TestFunction Only  
This is required e.g. for SourceTerms and BoundaryValues  
  
