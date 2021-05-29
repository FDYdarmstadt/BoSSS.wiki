#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[IInitializationContext](IInitializationContext.md 'BoSSS.Foundation.IO.IInitializationContext')
## IInitializationContext.Add&lt;T&gt;(IInitializer&lt;object&gt;, T) Method
Adds object [value](IInitializationContext_Add_5gcFHTOmvVZOp5TGtNEYbw.md#BoSSS_Foundation_IO_IInitializationContext_Add_T_(BoSSS_Foundation_IO_IInitializer_object__T)_value 'BoSSS.Foundation.IO.IInitializationContext.Add&lt;T&gt;(BoSSS.Foundation.IO.IInitializer&lt;object&gt;, T).value') to the cache  
```csharp
void Add<T>(BoSSS.Foundation.IO.IInitializer<object> initializer, T value);
```
#### Type parameters
<a name='BoSSS_Foundation_IO_IInitializationContext_Add_T_(BoSSS_Foundation_IO_IInitializer_object__T)_T'></a>
`T`  
The type of the object to be cached. Must match the generic type  
argument of the initializer  
  
#### Parameters
<a name='BoSSS_Foundation_IO_IInitializationContext_Add_T_(BoSSS_Foundation_IO_IInitializer_object__T)_initializer'></a>
`initializer` [BoSSS.Foundation.IO.IInitializer&lt;](IInitializer_T_.md 'BoSSS.Foundation.IO.IInitializer&lt;T&gt;')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[&gt;](IInitializer_T_.md 'BoSSS.Foundation.IO.IInitializer&lt;T&gt;')  
The initializer that has been used to create  
[value](IInitializationContext_Add_5gcFHTOmvVZOp5TGtNEYbw.md#BoSSS_Foundation_IO_IInitializationContext_Add_T_(BoSSS_Foundation_IO_IInitializer_object__T)_value 'BoSSS.Foundation.IO.IInitializationContext.Add&lt;T&gt;(BoSSS.Foundation.IO.IInitializer&lt;object&gt;, T).value').  
  
<a name='BoSSS_Foundation_IO_IInitializationContext_Add_T_(BoSSS_Foundation_IO_IInitializer_object__T)_value'></a>
`value` [T](IInitializationContext_Add_5gcFHTOmvVZOp5TGtNEYbw.md#BoSSS_Foundation_IO_IInitializationContext_Add_T_(BoSSS_Foundation_IO_IInitializer_object__T)_T 'BoSSS.Foundation.IO.IInitializationContext.Add&lt;T&gt;(BoSSS.Foundation.IO.IInitializer&lt;object&gt;, T).T')  
The object to be cached  
  
