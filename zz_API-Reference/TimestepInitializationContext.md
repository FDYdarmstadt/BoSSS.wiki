#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO')
## TimestepInitializationContext Class
A context for the initialization of objects for IO purposes. Its main  
purpose is the caching of objects such that they're not recreated or  
deserialized hundreds of times. This particular implementation has the  
scope of a grid object, i.e. it can be considered as a global cache for  
all objects living on the same grid.  
```csharp
public sealed class TimestepInitializationContext :
BoSSS.Foundation.IO.IInitializationContext
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; TimestepInitializationContext  

Implements [IInitializationContext](IInitializationContext.md 'BoSSS.Foundation.IO.IInitializationContext')  

| Constructors | |
| :--- | :--- |
| [TimestepInitializationContext(GridInitializationContext)](TimestepInitializationContext__ctor_6weMYtX6D1sjKZFgrsbv0Q.md 'BoSSS.Foundation.IO.TimestepInitializationContext.TimestepInitializationContext(BoSSS.Foundation.IO.GridInitializationContext)') | Constructor<br/> |

| Fields | |
| :--- | :--- |
| [objectDirectory](TimestepInitializationContext_objectDirectory.md 'BoSSS.Foundation.IO.TimestepInitializationContext.objectDirectory') | A directory of objects that have already been deserialized within<br/>this context.<br/> |
| [parentContext](TimestepInitializationContext_parentContext.md 'BoSSS.Foundation.IO.TimestepInitializationContext.parentContext') | Grid-global context for things like basis objects which don't<br/>depend on the actual time step.<br/> |

| Properties | |
| :--- | :--- |
| [GridData](TimestepInitializationContext_GridData.md 'BoSSS.Foundation.IO.TimestepInitializationContext.GridData') | Information about the grid.<br/> |

| Methods | |
| :--- | :--- |
| [Add&lt;T&gt;(IInitializer&lt;object&gt;, T)](TimestepInitializationContext_Add_ZZb0ayCQMIf6+JPXsblBgQ.md 'BoSSS.Foundation.IO.TimestepInitializationContext.Add&lt;T&gt;(BoSSS.Foundation.IO.IInitializer&lt;object&gt;, T)') | Adds the given [value](TimestepInitializationContext_Add_ZZb0ayCQMIf6+JPXsblBgQ.md#BoSSS_Foundation_IO_TimestepInitializationContext_Add_T_(BoSSS_Foundation_IO_IInitializer_object__T)_value 'BoSSS.Foundation.IO.TimestepInitializationContext.Add&lt;T&gt;(BoSSS.Foundation.IO.IInitializer&lt;object&gt;, T).value') to the list of cached<br/>objects. Depending [T](TimestepInitializationContext_Add_ZZb0ayCQMIf6+JPXsblBgQ.md#BoSSS_Foundation_IO_TimestepInitializationContext_Add_T_(BoSSS_Foundation_IO_IInitializer_object__T)_T 'BoSSS.Foundation.IO.TimestepInitializationContext.Add&lt;T&gt;(BoSSS.Foundation.IO.IInitializer&lt;object&gt;, T).T'), the object will either<br/>go to the local scope or to the grid-global scope (cf.<br/>[TimestepInitializationContext(GridInitializationContext)](TimestepInitializationContext__ctor_6weMYtX6D1sjKZFgrsbv0Q.md 'BoSSS.Foundation.IO.TimestepInitializationContext.TimestepInitializationContext(BoSSS.Foundation.IO.GridInitializationContext)'))<br/> |
| [TryGetValue&lt;T&gt;(IInitializer&lt;object&gt;, T)](TimestepInitializationContext_TryGetValue_tr3oZG1j7ppG5+yCrTIkXw.md 'BoSSS.Foundation.IO.TimestepInitializationContext.TryGetValue&lt;T&gt;(BoSSS.Foundation.IO.IInitializer&lt;object&gt;, T)') | Tries to retrieve a value for the given<br/>[initializer](TimestepInitializationContext_TryGetValue_tr3oZG1j7ppG5+yCrTIkXw.md#BoSSS_Foundation_IO_TimestepInitializationContext_TryGetValue_T_(BoSSS_Foundation_IO_IInitializer_object__T)_initializer 'BoSSS.Foundation.IO.TimestepInitializationContext.TryGetValue&lt;T&gt;(BoSSS.Foundation.IO.IInitializer&lt;object&gt;, T).initializer'). If the value is not in the local<br/>scope of this object, it will be tried to retrieve it from the<br/>grid-global scope (cf.<br/>[TimestepInitializationContext(GridInitializationContext)](TimestepInitializationContext__ctor_6weMYtX6D1sjKZFgrsbv0Q.md 'BoSSS.Foundation.IO.TimestepInitializationContext.TimestepInitializationContext(BoSSS.Foundation.IO.GridInitializationContext)'))<br/> |
