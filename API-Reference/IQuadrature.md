#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature')
## IQuadrature Interface
common methods for alll kinds of quadrature objects  
```csharp
public interface IQuadrature
```

Derived  
&#8627; [Quadrature&lt;TQuadRule,TDomain&gt;](Quadrature_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;')  

| Properties | |
| :--- | :--- |
| [CustomTimers](IQuadrature_CustomTimers.md 'BoSSS.Foundation.Quadrature.IQuadrature.CustomTimers') | Additional timers, which may be derived in derived classes, that are added to the performance analysis.<br/> |
| [CustomTimers_Names](IQuadrature_CustomTimers_Names.md 'BoSSS.Foundation.Quadrature.IQuadrature.CustomTimers_Names') | Names of the custom timers (see [CustomTimers](IQuadrature_CustomTimers.md 'BoSSS.Foundation.Quadrature.IQuadrature.CustomTimers')), for reference reasons in the log files.<br/>Index correlates with [CustomTimers](IQuadrature_CustomTimers.md 'BoSSS.Foundation.Quadrature.IQuadrature.CustomTimers');<br/> |
| [CustomTimers_RootPointer](IQuadrature_CustomTimers_RootPointer.md 'BoSSS.Foundation.Quadrature.IQuadrature.CustomTimers_RootPointer') | If one wants to establish a call tree among the custom timers, one can use this.<br/> |

| Methods | |
| :--- | :--- |
| [Execute()](IQuadrature_Execute().md 'BoSSS.Foundation.Quadrature.IQuadrature.Execute()') | execute the quadrature<br/> |
