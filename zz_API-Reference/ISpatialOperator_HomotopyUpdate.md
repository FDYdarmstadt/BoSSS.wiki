#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[ISpatialOperator](ISpatialOperator.md 'BoSSS.Foundation.ISpatialOperator')
## ISpatialOperator.HomotopyUpdate Property
A functionality which can be used to help a nonlinear solver to solve for "difficult" coefficients,  
e.g. high Reynolds numbers. The principal idea is to start at coefficient values which are   
"easy" to solve, e.g. a low Reynolds number, and successively increase the respective value   
until the target is reached. The solution with easier coefficients is then used as an   
initial guess for the solution of more difficult coefficients.  
This family of solutions are points on the so-called homotopy path.  
  
In order to support such a solver strategy, the user has to define the   
coefficient-update along a homotopy path; the path itself is parameterized from 0 to 1.  
At this member, the user has to specify delegates which handle the update of the coefficients  
at the homotopy path.  
- the input value for the delegate is a value between 0 and 1 (both including).   
- 0 should map to the most easy coefficient value, 1 maps to the target coefficient value.  
- in the body of the method, the respective scalars can be updated.  
```csharp
System.Collections.Generic.ICollection<System.Action<double>> HomotopyUpdate { get; }
```
#### Property Value
[System.Collections.Generic.ICollection&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.ICollection-1 'System.Collections.Generic.ICollection`1')[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.ICollection-1 'System.Collections.Generic.ICollection`1')
