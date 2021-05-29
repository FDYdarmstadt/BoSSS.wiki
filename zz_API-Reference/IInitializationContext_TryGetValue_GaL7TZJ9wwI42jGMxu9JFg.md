#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[IInitializationContext](IInitializationContext.md 'BoSSS.Foundation.IO.IInitializationContext')
## IInitializationContext.TryGetValue&lt;T&gt;(IInitializer&lt;object&gt;, T) Method
Tries to retrieve a value for the given  
[initializer](IInitializationContext_TryGetValue_GaL7TZJ9wwI42jGMxu9JFg.md#BoSSS_Foundation_IO_IInitializationContext_TryGetValue_T_(BoSSS_Foundation_IO_IInitializer_object__T)_initializer 'BoSSS.Foundation.IO.IInitializationContext.TryGetValue&lt;T&gt;(BoSSS.Foundation.IO.IInitializer&lt;object&gt;, T).initializer').  
```csharp
bool TryGetValue<T>(BoSSS.Foundation.IO.IInitializer<object> initializer, out T value);
```
#### Type parameters
<a name='BoSSS_Foundation_IO_IInitializationContext_TryGetValue_T_(BoSSS_Foundation_IO_IInitializer_object__T)_T'></a>
`T`  
The type of the object to be cached. Must match the generic type  
argument of the initializer  
  
#### Parameters
<a name='BoSSS_Foundation_IO_IInitializationContext_TryGetValue_T_(BoSSS_Foundation_IO_IInitializer_object__T)_initializer'></a>
`initializer` [BoSSS.Foundation.IO.IInitializer&lt;](IInitializer_T_.md 'BoSSS.Foundation.IO.IInitializer&lt;T&gt;')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[&gt;](IInitializer_T_.md 'BoSSS.Foundation.IO.IInitializer&lt;T&gt;')  
The initializer that has been used to create  
[value](IInitializationContext_TryGetValue_GaL7TZJ9wwI42jGMxu9JFg.md#BoSSS_Foundation_IO_IInitializationContext_TryGetValue_T_(BoSSS_Foundation_IO_IInitializer_object__T)_value 'BoSSS.Foundation.IO.IInitializationContext.TryGetValue&lt;T&gt;(BoSSS.Foundation.IO.IInitializer&lt;object&gt;, T).value').  
  
<a name='BoSSS_Foundation_IO_IInitializationContext_TryGetValue_T_(BoSSS_Foundation_IO_IInitializer_object__T)_value'></a>
`value` [T](IInitializationContext_TryGetValue_GaL7TZJ9wwI42jGMxu9JFg.md#BoSSS_Foundation_IO_IInitializationContext_TryGetValue_T_(BoSSS_Foundation_IO_IInitializer_object__T)_T 'BoSSS.Foundation.IO.IInitializationContext.TryGetValue&lt;T&gt;(BoSSS.Foundation.IO.IInitializer&lt;object&gt;, T).T')  
On exit: If the object has already been created by the given  
[initializer](IInitializationContext_TryGetValue_GaL7TZJ9wwI42jGMxu9JFg.md#BoSSS_Foundation_IO_IInitializationContext_TryGetValue_T_(BoSSS_Foundation_IO_IInitializer_object__T)_initializer 'BoSSS.Foundation.IO.IInitializationContext.TryGetValue&lt;T&gt;(BoSSS.Foundation.IO.IInitializer&lt;object&gt;, T).initializer'), the corresponding cached object.  
Otherwise, null is returned.  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True, if the object could be retrieved from the cache; false  
otherwise.  
