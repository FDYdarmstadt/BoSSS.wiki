#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature.FluxQuadCommon](BoSSS_Foundation_Quadrature_FluxQuadCommon.md 'BoSSS.Foundation.Quadrature.FluxQuadCommon')
## EquationComponentArgMapping&lt;T&gt; Class
used by the spatial operator (see [BoSSS.Foundation.SpatialOperator.GetArgMapping<T>](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Foundation.SpatialOperator.GetArgMapping<T> 'BoSSS.Foundation.SpatialOperator.GetArgMapping<T>'))  
to give a collection of all equation components   
of a certain type ([T](EquationComponentArgMapping_T_.md#BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_T__T 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;.T'))  
```csharp
public class EquationComponentArgMapping<T>
    where T : BoSSS.Foundation.IEquationComponent
```
#### Type parameters
<a name='BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_T__T'></a>
`T`  
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; EquationComponentArgMapping&lt;T&gt;  

| Constructors | |
| :--- | :--- |
| [EquationComponentArgMapping(ISpatialOperator, string, IList&lt;string&gt;, IList&lt;string&gt;, Func&lt;T,bool&gt;, Func&lt;IEquationComponent,IEquationComponent&gt;)](EquationComponentArgMapping_T___ctor_f71DgS+JCADULL_JNpToOg.md 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;.EquationComponentArgMapping(BoSSS.Foundation.ISpatialOperator, string, System.Collections.Generic.IList&lt;string&gt;, System.Collections.Generic.IList&lt;string&gt;, System.Func&lt;T,bool&gt;, System.Func&lt;BoSSS.Foundation.IEquationComponent,BoSSS.Foundation.IEquationComponent&gt;)') | ctor<br/> |

| Fields | |
| :--- | :--- |
| [AllToSub](EquationComponentArgMapping_T__AllToSub.md 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;.AllToSub') | content: the index of a DG - field (global field index within the integrator)<br /> |
| [m_AllComponentsOfMyType](EquationComponentArgMapping_T__m_AllComponentsOfMyType.md 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;.m_AllComponentsOfMyType') |  |
| [m_CoDomVarName](EquationComponentArgMapping_T__m_CoDomVarName.md 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;.m_CoDomVarName') |  |
| [NoOfArguments](EquationComponentArgMapping_T__NoOfArguments.md 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;.NoOfArguments') | content: number of arguments for each equation component; <br/>([ArgumentOrdering](IEquationComponent_ArgumentOrdering.md 'BoSSS.Foundation.IEquationComponent.ArgumentOrdering').Count) <br /><br/>index: equation component index; the order of the equation<br/>components is defined by [m_AllComponentsOfMyType](EquationComponentArgMapping_T__m_AllComponentsOfMyType.md 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;.m_AllComponentsOfMyType');<br/> |
| [NoOfParameters](EquationComponentArgMapping_T__NoOfParameters.md 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;.NoOfParameters') | content: number of parameters for each equation component; <br/>([ParameterOrdering](IEquationComponent_ParameterOrdering.md 'BoSSS.Foundation.IEquationComponent.ParameterOrdering').Count) <br /><br/>index: equation component index; the order of the equation<br/>components is defined by [m_AllComponentsOfMyType](EquationComponentArgMapping_T__m_AllComponentsOfMyType.md 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;.m_AllComponentsOfMyType');<br/> |

| Methods | |
| :--- | :--- |
| [GetArgMapping(ISpatialOperator, bool, Func&lt;T,bool&gt;, Func&lt;IEquationComponent,IEquationComponent&gt;)](EquationComponentArgMapping_T__GetArgMapping_2UAHSkKGjup1EQo+XGhzSw.md 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;.GetArgMapping(BoSSS.Foundation.ISpatialOperator, bool, System.Func&lt;T,bool&gt;, System.Func&lt;BoSSS.Foundation.IEquationComponent,BoSSS.Foundation.IEquationComponent&gt;)') | returns a collection of equation components of a certain type ([T](EquationComponentArgMapping_T_.md#BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_T__T 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;.T'))<br/> |
| [MapArguments(MultidimensionalArray[], T, bool)](EquationComponentArgMapping_T__MapArguments_2yRtK5i45Ys8q6vcE3O7qQ.md 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;.MapArguments(ilPSP.MultidimensionalArray[], T, bool)') | reorders the values of the domain variables ([FieldValues](EquationComponentArgMapping_T__MapArguments_2yRtK5i45Ys8q6vcE3O7qQ.md#BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_T__MapArguments(ilPSP_MultidimensionalArray___T_bool)_FieldValues 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;.MapArguments(ilPSP.MultidimensionalArray[], T, bool).FieldValues'))<br/>to comply with the argument and paramter ordering of component [comp](EquationComponentArgMapping_T__MapArguments_2yRtK5i45Ys8q6vcE3O7qQ.md#BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_T__MapArguments(ilPSP_MultidimensionalArray___T_bool)_comp 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;.MapArguments(ilPSP.MultidimensionalArray[], T, bool).comp').<br/> |
