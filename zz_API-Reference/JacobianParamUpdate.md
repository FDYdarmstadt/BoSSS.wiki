#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## JacobianParamUpdate Class
Utility to define parameter variables for Jacobian operators ([GetJacobiOperator(int)](SpatialOperator_GetJacobiOperator_gMZZeN9XDo+7RdDs5mdh0g.md 'BoSSS.Foundation.SpatialOperator.GetJacobiOperator(int)'))  
```csharp
public class JacobianParamUpdate
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; JacobianParamUpdate  

| Constructors | |
| :--- | :--- |
| [JacobianParamUpdate(IEnumerable&lt;string&gt;, IEnumerable&lt;string&gt;, List&lt;IEquationComponent&gt;, Func&lt;IEquationComponent,TermActivationFlags&gt;, int)](JacobianParamUpdate__ctor_4vYluQrLpFynXYik7naoNA.md 'BoSSS.Foundation.JacobianParamUpdate.JacobianParamUpdate(System.Collections.Generic.IEnumerable&lt;string&gt;, System.Collections.Generic.IEnumerable&lt;string&gt;, System.Collections.Generic.List&lt;BoSSS.Foundation.IEquationComponent&gt;, System.Func&lt;BoSSS.Foundation.IEquationComponent,BoSSS.Foundation.TermActivationFlags&gt;, int)') | Not intended for direct user interaction, but for use by [GetJacobiOperator(int)](SpatialOperator_GetJacobiOperator_gMZZeN9XDo+7RdDs5mdh0g.md 'BoSSS.Foundation.SpatialOperator.GetJacobiOperator(int)') |

| Properties | |
| :--- | :--- |
| [JacobianParameterVars](JacobianParamUpdate_JacobianParameterVars.md 'BoSSS.Foundation.JacobianParamUpdate.JacobianParameterVars') | List of parameter variables required for the Jacobian. <br/> |

| Methods | |
| :--- | :--- |
| [AllocateParameters(IReadOnlyDictionary&lt;string,DGField&gt;)](JacobianParamUpdate_AllocateParameters_BkCZy0xSFBj26ZMexkQmMQ.md 'BoSSS.Foundation.JacobianParamUpdate.AllocateParameters(System.Collections.Generic.IReadOnlyDictionary&lt;string,BoSSS.Foundation.DGField&gt;)') | creates clones of the domain fields to store parameter fields;<br/>compiles with [DelParameterFactory(IReadOnlyDictionary&lt;string,DGField&gt;)](BoSSS_Foundation_DelParameterFactory_edBhXx2PRaV03DfxBHLd0A.md 'BoSSS.Foundation.DelParameterFactory(System.Collections.Generic.IReadOnlyDictionary&lt;string,BoSSS.Foundation.DGField&gt;)') |
| [FindJacobianParams(int, string[], Func&lt;IEquationComponent,TermActivationFlags&gt;)](JacobianParamUpdate_FindJacobianParams_LC6qsTn1TeV902mSreChbg.md 'BoSSS.Foundation.JacobianParamUpdate.FindJacobianParams(int, string[], System.Func&lt;BoSSS.Foundation.IEquationComponent,BoSSS.Foundation.TermActivationFlags&gt;)') | Implementation of constructor functionality.<br/> |
| [PerformUpdate(double, IReadOnlyDictionary&lt;string,DGField&gt;, IReadOnlyDictionary&lt;string,DGField&gt;)](JacobianParamUpdate_PerformUpdate_72boGJRPScl+g5jQNEThgg.md 'BoSSS.Foundation.JacobianParamUpdate.PerformUpdate(double, System.Collections.Generic.IReadOnlyDictionary&lt;string,BoSSS.Foundation.DGField&gt;, System.Collections.Generic.IReadOnlyDictionary&lt;string,BoSSS.Foundation.DGField&gt;)') | Parameter update function, <br/>compatible with [DelPartialParameterUpdate(double, IReadOnlyDictionary&lt;string,DGField&gt;, IReadOnlyDictionary&lt;string,DGField&gt;)](BoSSS_Foundation_DelPartialParameterUpdate_JDfloIRS_L8hN0sdmqQ2lQ.md 'BoSSS.Foundation.DelPartialParameterUpdate(double, System.Collections.Generic.IReadOnlyDictionary&lt;string,BoSSS.Foundation.DGField&gt;, System.Collections.Generic.IReadOnlyDictionary&lt;string,BoSSS.Foundation.DGField&gt;)').<br/> |
