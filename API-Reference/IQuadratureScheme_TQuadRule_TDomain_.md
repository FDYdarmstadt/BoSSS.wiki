#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature')
## IQuadratureScheme&lt;TQuadRule,TDomain&gt; Interface
Defines a mapping between quadrature rule factories (see  
[IQuadRuleFactory&lt;TQuadRule&gt;](IQuadRuleFactory_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;')) and the domains in which they should  
be used. The main purpose of implementations is to provide a measure to  
represent different domains and their different requirements on  
quadrature rules by a single object that can optimize the use of  
resources (see [Compile(IGridData, int)](IQuadratureScheme_TQuadRule_TDomain__Compile_+UHF0boNzwTeDmi43rBAUw.md 'BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;TQuadRule,TDomain&gt;.Compile(BoSSS.Foundation.Grid.IGridData, int)'))  
```csharp
public interface IQuadratureScheme<out TQuadRule,out TDomain>
    where TQuadRule : BoSSS.Foundation.Quadrature.QuadRule
    where TDomain : BoSSS.Foundation.Grid.ExecutionMask
```
#### Type parameters
<a name='BoSSS_Foundation_Quadrature_IQuadratureScheme_TQuadRule_TDomain__TQuadRule'></a>
`TQuadRule`  
The type of the individual quadrature rules  
  
<a name='BoSSS_Foundation_Quadrature_IQuadratureScheme_TQuadRule_TDomain__TDomain'></a>
`TDomain`  
The type of the individual domains.  
  

Derived  
&#8627; [QuadratureScheme&lt;TQuadRule,TDomain&gt;](QuadratureScheme_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;')  

| Properties | |
| :--- | :--- |
| [Domain](IQuadratureScheme_TQuadRule_TDomain__Domain.md 'BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;TQuadRule,TDomain&gt;.Domain') |  |
| [FactoryChain](IQuadratureScheme_TQuadRule_TDomain__FactoryChain.md 'BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;TQuadRule,TDomain&gt;.FactoryChain') | Quadrature rule factories which should be applied. The higher<br/>quadrature rules (those at higher indices) dominate, i.e. they<br/>overwrite the lower ones.<br/> |

| Methods | |
| :--- | :--- |
| [Compile(IGridData, int)](IQuadratureScheme_TQuadRule_TDomain__Compile_+UHF0boNzwTeDmi43rBAUw.md 'BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;TQuadRule,TDomain&gt;.Compile(BoSSS.Foundation.Grid.IGridData, int)') | Compiles the chain of factories (see [FactoryChain](IQuadratureScheme_TQuadRule_TDomain__FactoryChain.md 'BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;TQuadRule,TDomain&gt;.FactoryChain'))<br/>into a composite quadrature rules, i.e. a fixed mapping of chunks<br/>and quadrature rules.<br/> |
