#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature')
## QuadratureScheme&lt;TQuadRule,TDomain&gt; Class
Base class for all quadrature schemes. Inherit from this class in order  
to fix a specific combination of the type of quadrature rule and the  
type of the occurring domains.  
```csharp
public abstract class QuadratureScheme<TQuadRule,TDomain> :
BoSSS.Foundation.Quadrature.IQuadratureScheme<TQuadRule, TDomain>
    where TQuadRule : BoSSS.Foundation.Quadrature.QuadRule
    where TDomain : BoSSS.Foundation.Grid.ExecutionMask
```
#### Type parameters
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_TQuadRule_TDomain__TQuadRule'></a>
`TQuadRule`  
[IQuadratureScheme&lt;TQuadRule,TDomain&gt;](IQuadratureScheme_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;TQuadRule,TDomain&gt;')
  
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_TQuadRule_TDomain__TDomain'></a>
`TDomain`  
[IQuadratureScheme&lt;TQuadRule,TDomain&gt;](IQuadratureScheme_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;TQuadRule,TDomain&gt;')
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; QuadratureScheme&lt;TQuadRule,TDomain&gt;  

Derived  
&#8627; [CellBoundaryQuadratureScheme](CellBoundaryQuadratureScheme.md 'BoSSS.Foundation.Quadrature.CellBoundaryQuadratureScheme')  
&#8627; [CellQuadratureScheme](CellQuadratureScheme.md 'BoSSS.Foundation.Quadrature.CellQuadratureScheme')  
&#8627; [EdgeQuadratureScheme](EdgeQuadratureScheme.md 'BoSSS.Foundation.Quadrature.EdgeQuadratureScheme')  

Implements [BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;](IQuadratureScheme_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;TQuadRule,TDomain&gt;')[TQuadRule](QuadratureScheme_TQuadRule_TDomain_.md#BoSSS_Foundation_Quadrature_QuadratureScheme_TQuadRule_TDomain__TQuadRule 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.TQuadRule')[,](IQuadratureScheme_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;TQuadRule,TDomain&gt;')[TDomain](QuadratureScheme_TQuadRule_TDomain_.md#BoSSS_Foundation_Quadrature_QuadratureScheme_TQuadRule_TDomain__TDomain 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.TDomain')[&gt;](IQuadratureScheme_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;TQuadRule,TDomain&gt;')  

| Constructors | |
| :--- | :--- |
| [QuadratureScheme(bool, TDomain)](QuadratureScheme_TQuadRule_TDomain___ctor_F7I7l1N1c28+8SibvGV47w.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.QuadratureScheme(bool, TDomain)') | Creates a scheme with a given background domain.<br/> |

| Fields | |
| :--- | :--- |
| [factoryChain](QuadratureScheme_TQuadRule_TDomain__factoryChain.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.factoryChain') | [FactoryChain](IQuadratureScheme_TQuadRule_TDomain__FactoryChain.md 'BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;TQuadRule,TDomain&gt;.FactoryChain') |

| Properties | |
| :--- | :--- |
| [Domain](QuadratureScheme_TQuadRule_TDomain__Domain.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.Domain') | The background domain, see<br/>[Domain](IQuadratureScheme_TQuadRule_TDomain__Domain.md 'BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;TQuadRule,TDomain&gt;.Domain') |
| [FactoryChain](QuadratureScheme_TQuadRule_TDomain__FactoryChain.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.FactoryChain') | [FactoryChain](IQuadratureScheme_TQuadRule_TDomain__FactoryChain.md 'BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;TQuadRule,TDomain&gt;.FactoryChain') |

| Methods | |
| :--- | :--- |
| [AddFactoryDomainPair(IQuadRuleFactory&lt;TQuadRule&gt;, TDomain, Nullable&lt;int&gt;)](QuadratureScheme_TQuadRule_TDomain__AddFactoryDomainPair_kV56Vg4czdoNnq4xDWqTEw.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.AddFactoryDomainPair(BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;, TDomain, System.Nullable&lt;int&gt;)') | Allows to add factories to [FactoryChain](QuadratureScheme_TQuadRule_TDomain__FactoryChain.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.FactoryChain'). Factories<br/>added  will  over the ones that have<br/>been added earlier. That is, in case of conflicts (more than one<br/>factory assigned to the same (sub-)domain), the one added later<br/>will be chosen.<br/> |
| [Compile(IGridData, int)](QuadratureScheme_TQuadRule_TDomain__Compile_ldleghGEu3N2OImHVXIFYg.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.Compile(BoSSS.Foundation.Grid.IGridData, int)') | [Compile(IGridData, int)](IQuadratureScheme_TQuadRule_TDomain__Compile_+UHF0boNzwTeDmi43rBAUw.md 'BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;TQuadRule,TDomain&gt;.Compile(BoSSS.Foundation.Grid.IGridData, int)') |
| [GetDefaultDomain(IGridData)](QuadratureScheme_TQuadRule_TDomain__GetDefaultDomain_SxiySRl7UP5UiBvJZFvvtA.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.GetDefaultDomain(BoSSS.Foundation.Grid.IGridData)') | Implement this method by returning a default domain, e.g. all cells<br/>or edges of the grid.<br/> |
| [GetDefaultRuleFactory(IGridData, RefElement)](QuadratureScheme_TQuadRule_TDomain__GetDefaultRuleFactory_B7QnHNFLTyi+GyFOWoHCUA.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.GetDefaultRuleFactory(BoSSS.Foundation.Grid.IGridData, BoSSS.Foundation.Grid.RefElements.RefElement)') | Implement this method by returning a default factory that should<br/>be valid in the standard case (e.g., that returns Gauss rules for<br/>the reference element [elem](QuadratureScheme_TQuadRule_TDomain__GetDefaultRuleFactory_B7QnHNFLTyi+GyFOWoHCUA.md#BoSSS_Foundation_Quadrature_QuadratureScheme_TQuadRule_TDomain__GetDefaultRuleFactory(BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Grid_RefElements_RefElement)_elem 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.GetDefaultRuleFactory(BoSSS.Foundation.Grid.IGridData, BoSSS.Foundation.Grid.RefElements.RefElement).elem'))<br/> |
| [GetDomainForRefElement(RefElement, IGridData)](QuadratureScheme_TQuadRule_TDomain__GetDomainForRefElement_yNfbtJW_DMlrCHwNCguBlg.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.GetDomainForRefElement(BoSSS.Foundation.Grid.RefElements.RefElement, BoSSS.Foundation.Grid.IGridData)') | Constructs the [ExecutionMask](ExecutionMask.md 'BoSSS.Foundation.Grid.ExecutionMask') of the appropriate type<br/>containing all cells/edges with reference element [E](QuadratureScheme_TQuadRule_TDomain__GetDomainForRefElement_yNfbtJW_DMlrCHwNCguBlg.md#BoSSS_Foundation_Quadrature_QuadratureScheme_TQuadRule_TDomain__GetDomainForRefElement(BoSSS_Foundation_Grid_RefElements_RefElement_BoSSS_Foundation_Grid_IGridData)_E 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.GetDomainForRefElement(BoSSS.Foundation.Grid.RefElements.RefElement, BoSSS.Foundation.Grid.IGridData).E') |
#### See Also
- [IQuadratureScheme&lt;TQuadRule,TDomain&gt;](IQuadratureScheme_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;TQuadRule,TDomain&gt;')
