#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO')
## IInitializationContext Interface
A context for the initialization of objects for IO purposes. Its main  
purpose is the caching of objects such that they're not recreated or  
deserialized hundreds of times.  
```csharp
public interface IInitializationContext
```

Derived  
&#8627; [GridInitializationContext](GridInitializationContext.md 'BoSSS.Foundation.IO.GridInitializationContext')  
&#8627; [TimestepInitializationContext](TimestepInitializationContext.md 'BoSSS.Foundation.IO.TimestepInitializationContext')  

| Properties | |
| :--- | :--- |
| [GridData](IInitializationContext_GridData.md 'BoSSS.Foundation.IO.IInitializationContext.GridData') | Information about the grid.<br/> |

| Methods | |
| :--- | :--- |
| [Add&lt;T&gt;(IInitializer&lt;object&gt;, T)](IInitializationContext_Add_5gcFHTOmvVZOp5TGtNEYbw.md 'BoSSS.Foundation.IO.IInitializationContext.Add&lt;T&gt;(BoSSS.Foundation.IO.IInitializer&lt;object&gt;, T)') | Adds object [value](IInitializationContext_Add_5gcFHTOmvVZOp5TGtNEYbw.md#BoSSS_Foundation_IO_IInitializationContext_Add_T_(BoSSS_Foundation_IO_IInitializer_object__T)_value 'BoSSS.Foundation.IO.IInitializationContext.Add&lt;T&gt;(BoSSS.Foundation.IO.IInitializer&lt;object&gt;, T).value') to the cache<br/> |
| [TryGetValue&lt;T&gt;(IInitializer&lt;object&gt;, T)](IInitializationContext_TryGetValue_GaL7TZJ9wwI42jGMxu9JFg.md 'BoSSS.Foundation.IO.IInitializationContext.TryGetValue&lt;T&gt;(BoSSS.Foundation.IO.IInitializer&lt;object&gt;, T)') | Tries to retrieve a value for the given<br/>[initializer](IInitializationContext_TryGetValue_GaL7TZJ9wwI42jGMxu9JFg.md#BoSSS_Foundation_IO_IInitializationContext_TryGetValue_T_(BoSSS_Foundation_IO_IInitializer_object__T)_initializer 'BoSSS.Foundation.IO.IInitializationContext.TryGetValue&lt;T&gt;(BoSSS.Foundation.IO.IInitializer&lt;object&gt;, T).initializer').<br/> |
