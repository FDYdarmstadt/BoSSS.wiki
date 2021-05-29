#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[IEquationComponentExtension](IEquationComponentExtension.md 'BoSSS.Foundation.IEquationComponentExtension')
## IEquationComponentExtension.Evaluate(SpatialOperator, IList&lt;DGField&gt;, IList&lt;DGField&gt;, double) Method
Another wrapper for  
[Evaluate(SpatialOperator,double,double,CoordinateMapping,IList<DGField>,CoordinateMapping,SubGrid,EdgeQuadratureScheme,CellQuadratureScheme,SubGridBoundaryModes)](https://docs.microsoft.com/en-us/dotnet/api/Evaluate#Evaluate_SpatialOperator,double,double,CoordinateMapping,IList<DGField>,CoordinateMapping,SubGrid,EdgeQuadratureScheme,CellQuadratureScheme,SubGridBoundaryModes_ 'Evaluate(SpatialOperator,double,double,CoordinateMapping,IList<DGField>,CoordinateMapping,SubGrid,EdgeQuadratureScheme,CellQuadratureScheme,SubGridBoundaryModes)')
```csharp
public static void Evaluate(this BoSSS.Foundation.SpatialOperator op, System.Collections.Generic.IList<BoSSS.Foundation.DGField> DomainFields, System.Collections.Generic.IList<BoSSS.Foundation.DGField> CodomainFields, double time=double.NaN);
```
#### Parameters
<a name='BoSSS_Foundation_IEquationComponentExtension_Evaluate(BoSSS_Foundation_SpatialOperator_System_Collections_Generic_IList_BoSSS_Foundation_DGField__System_Collections_Generic_IList_BoSSS_Foundation_DGField__double)_op'></a>
`op` [SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator')  
  
<a name='BoSSS_Foundation_IEquationComponentExtension_Evaluate(BoSSS_Foundation_SpatialOperator_System_Collections_Generic_IList_BoSSS_Foundation_DGField__System_Collections_Generic_IList_BoSSS_Foundation_DGField__double)_DomainFields'></a>
`DomainFields` [System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[DGField](DGField.md 'BoSSS.Foundation.DGField')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
the domain variables; the number of elements  
must be equal to the number of elements in the [DomainVar](https://docs.microsoft.com/en-us/dotnet/api/DomainVar 'DomainVar')-list;  
  
<a name='BoSSS_Foundation_IEquationComponentExtension_Evaluate(BoSSS_Foundation_SpatialOperator_System_Collections_Generic_IList_BoSSS_Foundation_DGField__System_Collections_Generic_IList_BoSSS_Foundation_DGField__double)_CodomainFields'></a>
`CodomainFields` [System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[DGField](DGField.md 'BoSSS.Foundation.DGField')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
the codomain variables; the number of elements  
must be equal to the number of elements in the [CodomainVar](https://docs.microsoft.com/en-us/dotnet/api/CodomainVar 'CodomainVar')-list;  
  
<a name='BoSSS_Foundation_IEquationComponentExtension_Evaluate(BoSSS_Foundation_SpatialOperator_System_Collections_Generic_IList_BoSSS_Foundation_DGField__System_Collections_Generic_IList_BoSSS_Foundation_DGField__double)_time'></a>
`time` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
### Remarks
If some of the input field, i.e. some element of [DomainFields](IEquationComponentExtension_Evaluate_ejz5aEy2xlVl5qXBSj97PQ.md#BoSSS_Foundation_IEquationComponentExtension_Evaluate(BoSSS_Foundation_SpatialOperator_System_Collections_Generic_IList_BoSSS_Foundation_DGField__System_Collections_Generic_IList_BoSSS_Foundation_DGField__double)_DomainFields 'BoSSS.Foundation.IEquationComponentExtension.Evaluate(BoSSS.Foundation.SpatialOperator, System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, double).DomainFields'), is contained in the   
output fields, i.e. in the list [CodomainFields](IEquationComponentExtension_Evaluate_ejz5aEy2xlVl5qXBSj97PQ.md#BoSSS_Foundation_IEquationComponentExtension_Evaluate(BoSSS_Foundation_SpatialOperator_System_Collections_Generic_IList_BoSSS_Foundation_DGField__System_Collections_Generic_IList_BoSSS_Foundation_DGField__double)_CodomainFields 'BoSSS.Foundation.IEquationComponentExtension.Evaluate(BoSSS.Foundation.SpatialOperator, System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, double).CodomainFields'), these DG fields will be cloned to ensure   
correct operation of the operator evaluation.<br />  
It is not a good choice to use this   
function if this operator should be evaluated multiple times  
and   
contains linear components (i.e. [ContainsLinear](https://docs.microsoft.com/en-us/dotnet/api/ContainsLinear 'ContainsLinear') returns true);  
If the later one is the case, the matrix which represents  
the linear components of the operator must be computed first, which is computational- and  
memory - intensive;  
After execution of this method, the matrix will be lost;  
If multiple evaluation is desired, the [Evaluator](https://docs.microsoft.com/en-us/dotnet/api/Evaluator 'Evaluator')-class should be used,  
in which the matrix of the operator will persist;  
However, if no linear components are present, the performance of this function should  
be almost comparable to the use of the [Evaluator](https://docs.microsoft.com/en-us/dotnet/api/Evaluator 'Evaluator')-class;  
