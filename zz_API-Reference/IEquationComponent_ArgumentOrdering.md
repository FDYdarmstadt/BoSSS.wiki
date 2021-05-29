#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent')
## IEquationComponent.ArgumentOrdering Property
Defines the order in which numerical values are provided as Arguments for the  
flux functions (domain variables).  
E.g., if this property returns the array {"u","v","w"},  
the values of u,v,w  are put into into the `Uin`,`Uout`-arguments   
of the flux function when they are called.  
```csharp
System.Collections.Generic.IList<string> ArgumentOrdering { get; }
```
#### Property Value
[System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')
