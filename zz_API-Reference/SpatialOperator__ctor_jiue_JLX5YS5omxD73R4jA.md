#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator')
## SpatialOperator.SpatialOperator(IList&lt;string&gt;, IList&lt;string&gt;, IList&lt;string&gt;, Func&lt;int[],int[],int[],int&gt;) Constructor
constructor;   
```csharp
public SpatialOperator(System.Collections.Generic.IList<string> __DomainVar, System.Collections.Generic.IList<string> __ParameterVar, System.Collections.Generic.IList<string> __CoDomainVar, System.Func<int[],int[],int[],int> QuadOrderFunc);
```
#### Parameters
<a name='BoSSS_Foundation_SpatialOperator_SpatialOperator(System_Collections_Generic_IList_string__System_Collections_Generic_IList_string__System_Collections_Generic_IList_string__System_Func_int___int___int___int_)___DomainVar'></a>
`__DomainVar` [System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
variable names in the Domain of the spatial differential operator  
  
<a name='BoSSS_Foundation_SpatialOperator_SpatialOperator(System_Collections_Generic_IList_string__System_Collections_Generic_IList_string__System_Collections_Generic_IList_string__System_Func_int___int___int___int_)___ParameterVar'></a>
`__ParameterVar` [System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
variable names of the parameter variables; this list is optional, i.e. it   
can be null;  
  
<a name='BoSSS_Foundation_SpatialOperator_SpatialOperator(System_Collections_Generic_IList_string__System_Collections_Generic_IList_string__System_Collections_Generic_IList_string__System_Func_int___int___int___int_)___CoDomainVar'></a>
`__CoDomainVar` [System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
variable names in the Codomain of the spatial differential operator  
  
<a name='BoSSS_Foundation_SpatialOperator_SpatialOperator(System_Collections_Generic_IList_string__System_Collections_Generic_IList_string__System_Collections_Generic_IList_string__System_Func_int___int___int___int_)_QuadOrderFunc'></a>
`QuadOrderFunc` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')  
E.g., one of the members of [QuadOrderFunc](QuadOrderFunc.md 'BoSSS.Foundation.QuadOrderFunc').
  
