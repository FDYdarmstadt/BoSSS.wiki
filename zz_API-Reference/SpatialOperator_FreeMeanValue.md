#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator')
## SpatialOperator.FreeMeanValue Property
Notifies the solver that the mean value for a specific value is floating.  
An example is e.g. the pressure in the incompressible Navier-Stokes equation with all-walls boundary condition.  
- key: the name of some domain variable  
- value: false, if the mean value of the solution  is defined, true if the mean value  of the solution is floating (i.e. for some solution u, u + constant is also a solution).  
```csharp
public System.Collections.Generic.IDictionary<string,bool> FreeMeanValue { get; }
```
#### Property Value
[System.Collections.Generic.IDictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')

Implements [FreeMeanValue](ISpatialOperator_FreeMeanValue.md 'BoSSS.Foundation.ISpatialOperator.FreeMeanValue')  
