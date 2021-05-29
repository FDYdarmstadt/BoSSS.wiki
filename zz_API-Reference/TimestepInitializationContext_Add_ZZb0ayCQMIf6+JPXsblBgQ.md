#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[TimestepInitializationContext](TimestepInitializationContext.md 'BoSSS.Foundation.IO.TimestepInitializationContext')
## TimestepInitializationContext.Add&lt;T&gt;(IInitializer&lt;object&gt;, T) Method
Adds the given [value](TimestepInitializationContext_Add_ZZb0ayCQMIf6+JPXsblBgQ.md#BoSSS_Foundation_IO_TimestepInitializationContext_Add_T_(BoSSS_Foundation_IO_IInitializer_object__T)_value 'BoSSS.Foundation.IO.TimestepInitializationContext.Add&lt;T&gt;(BoSSS.Foundation.IO.IInitializer&lt;object&gt;, T).value') to the list of cached  
objects. Depending [T](TimestepInitializationContext_Add_ZZb0ayCQMIf6+JPXsblBgQ.md#BoSSS_Foundation_IO_TimestepInitializationContext_Add_T_(BoSSS_Foundation_IO_IInitializer_object__T)_T 'BoSSS.Foundation.IO.TimestepInitializationContext.Add&lt;T&gt;(BoSSS.Foundation.IO.IInitializer&lt;object&gt;, T).T'), the object will either  
go to the local scope or to the grid-global scope (cf.  
[TimestepInitializationContext(GridInitializationContext)](TimestepInitializationContext__ctor_6weMYtX6D1sjKZFgrsbv0Q.md 'BoSSS.Foundation.IO.TimestepInitializationContext.TimestepInitializationContext(BoSSS.Foundation.IO.GridInitializationContext)'))  
```csharp
public void Add<T>(BoSSS.Foundation.IO.IInitializer<object> initializer, T value);
```
#### Type parameters
<a name='BoSSS_Foundation_IO_TimestepInitializationContext_Add_T_(BoSSS_Foundation_IO_IInitializer_object__T)_T'></a>
`T`  
The of the [value](TimestepInitializationContext_Add_ZZb0ayCQMIf6+JPXsblBgQ.md#BoSSS_Foundation_IO_TimestepInitializationContext_Add_T_(BoSSS_Foundation_IO_IInitializer_object__T)_value 'BoSSS.Foundation.IO.TimestepInitializationContext.Add&lt;T&gt;(BoSSS.Foundation.IO.IInitializer&lt;object&gt;, T).value')
  
#### Parameters
<a name='BoSSS_Foundation_IO_TimestepInitializationContext_Add_T_(BoSSS_Foundation_IO_IInitializer_object__T)_initializer'></a>
`initializer` [BoSSS.Foundation.IO.IInitializer&lt;](IInitializer_T_.md 'BoSSS.Foundation.IO.IInitializer&lt;T&gt;')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[&gt;](IInitializer_T_.md 'BoSSS.Foundation.IO.IInitializer&lt;T&gt;')  
The initializer that has been used to created  
[value](TimestepInitializationContext_Add_ZZb0ayCQMIf6+JPXsblBgQ.md#BoSSS_Foundation_IO_TimestepInitializationContext_Add_T_(BoSSS_Foundation_IO_IInitializer_object__T)_value 'BoSSS.Foundation.IO.TimestepInitializationContext.Add&lt;T&gt;(BoSSS.Foundation.IO.IInitializer&lt;object&gt;, T).value')
  
<a name='BoSSS_Foundation_IO_TimestepInitializationContext_Add_T_(BoSSS_Foundation_IO_IInitializer_object__T)_value'></a>
`value` [T](TimestepInitializationContext_Add_ZZb0ayCQMIf6+JPXsblBgQ.md#BoSSS_Foundation_IO_TimestepInitializationContext_Add_T_(BoSSS_Foundation_IO_IInitializer_object__T)_T 'BoSSS.Foundation.IO.TimestepInitializationContext.Add&lt;T&gt;(BoSSS.Foundation.IO.IInitializer&lt;object&gt;, T).T')  
The value to be cached.  
  

Implements [Add<T>(IInitializer<object>, T)](IInitializationContext_Add_5gcFHTOmvVZOp5TGtNEYbw.md 'BoSSS.Foundation.IO.IInitializationContext.Add&lt;T&gt;(BoSSS.Foundation.IO.IInitializer&lt;object&gt;, T)')  
