#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator')
## SpatialOperator.SpatialOperator(int, int, Func&lt;int[],int[],int[],int&gt;, string[]) Constructor
ctor  
```csharp
public SpatialOperator(int NoOfDomFields, int NoOfCodomFields, System.Func<int[],int[],int[],int> QuadOrderFunc, params string[] __varnames);
```
#### Parameters
<a name='BoSSS_Foundation_SpatialOperator_SpatialOperator(int_int_System_Func_int___int___int___int__string__)_NoOfDomFields'></a>
`NoOfDomFields` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
number of domain fields
  
<a name='BoSSS_Foundation_SpatialOperator_SpatialOperator(int_int_System_Func_int___int___int___int__string__)_NoOfCodomFields'></a>
`NoOfCodomFields` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
number of codomain fields
  
<a name='BoSSS_Foundation_SpatialOperator_SpatialOperator(int_int_System_Func_int___int___int___int__string__)_QuadOrderFunc'></a>
`QuadOrderFunc` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')  
E.g., one of the members of [QuadOrderFunc](QuadOrderFunc.md 'BoSSS.Foundation.QuadOrderFunc').
  
<a name='BoSSS_Foundation_SpatialOperator_SpatialOperator(int_int_System_Func_int___int___int___int__string__)___varnames'></a>
`__varnames` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
names of domain variables   
(entries 0 to ([NoOfDomFields](SpatialOperator__ctor_mYSEyqwdz4TUFWfj18Wjrw.md#BoSSS_Foundation_SpatialOperator_SpatialOperator(int_int_System_Func_int___int___int___int__string__)_NoOfDomFields 'BoSSS.Foundation.SpatialOperator.SpatialOperator(int, int, System.Func&lt;int[],int[],int[],int&gt;, string[]).NoOfDomFields')-1)),  
followed by the names of the codomain variables  
(entries [NoOfDomFields](SpatialOperator__ctor_mYSEyqwdz4TUFWfj18Wjrw.md#BoSSS_Foundation_SpatialOperator_SpatialOperator(int_int_System_Func_int___int___int___int__string__)_NoOfDomFields 'BoSSS.Foundation.SpatialOperator.SpatialOperator(int, int, System.Func&lt;int[],int[],int[],int&gt;, string[]).NoOfDomFields') to ([NoOfDomFields](SpatialOperator__ctor_mYSEyqwdz4TUFWfj18Wjrw.md#BoSSS_Foundation_SpatialOperator_SpatialOperator(int_int_System_Func_int___int___int___int__string__)_NoOfDomFields 'BoSSS.Foundation.SpatialOperator.SpatialOperator(int, int, System.Func&lt;int[],int[],int[],int&gt;, string[]).NoOfDomFields')+[NoOfCodomFields](SpatialOperator__ctor_mYSEyqwdz4TUFWfj18Wjrw.md#BoSSS_Foundation_SpatialOperator_SpatialOperator(int_int_System_Func_int___int___int___int__string__)_NoOfCodomFields 'BoSSS.Foundation.SpatialOperator.SpatialOperator(int, int, System.Func&lt;int[],int[],int[],int&gt;, string[]).NoOfCodomFields')-1));  
  
