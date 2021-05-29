#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## INonlinearSource Interface
defines a nonlinear source term.  
```math   
s(\vec{U},v) = \int_{\Omega} f(\vec{U}) v \ \mathrm{dV}  
```  
```csharp
public interface INonlinearSource :
BoSSS.Foundation.IEquationComponent
```

Derived  
&#8627; [AbsSource](DGField_AbsSource.md 'BoSSS.Foundation.DGField.AbsSource')  
&#8627; [MultiplySource](DGField_MultiplySource.md 'BoSSS.Foundation.DGField.MultiplySource')  
&#8627; [PowSource](DGField_PowSource.md 'BoSSS.Foundation.DGField.PowSource')  
&#8627; [ProjectFunctionSource](DGField_ProjectFunctionSource.md 'BoSSS.Foundation.DGField.ProjectFunctionSource')  
&#8627; [QuotientSource](DGField_QuotientSource.md 'BoSSS.Foundation.DGField.QuotientSource')  

Implements [IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent')  

| Methods | |
| :--- | :--- |
| [Source(double, MultidimensionalArray, MultidimensionalArray[], int, int, int, MultidimensionalArray)](INonlinearSource_Source_KkVZxNH78w6R7YF4cpbFUQ.md 'BoSSS.Foundation.INonlinearSource.Source(double, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray[], int, int, int, ilPSP.MultidimensionalArray)') | the point-wise source term ;<br/> |
