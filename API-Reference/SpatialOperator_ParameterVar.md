#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator')
## SpatialOperator.ParameterVar Property
names of (DG-) variables which act as parameters;   
Their role is pretty similar to those of the domain variables, and for nonlinear  
fluxes, there is no difference.  
However, for <em>linear</em> fluxes, they can be used to provide some   
space-depended properties as DG-fields, e.g. for providing boundary conditions  
or if the linear operator is some linearization of some nonlinear operator.  
```csharp
public System.Collections.Generic.IList<string> ParameterVar { get; }
```
#### Property Value
[System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')

Implements [ParameterVar](ISpatialOperator_ParameterVar.md 'BoSSS.Foundation.ISpatialOperator.ParameterVar')  
