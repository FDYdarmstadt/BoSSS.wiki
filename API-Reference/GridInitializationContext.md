#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO')
## GridInitializationContext Class
A context for the initialization of objects for IO purposes. Its main  
purpose is the caching of objects such that they're not recreated or  
deserialized hundreds of times. This particular implementation has the  
scope of a grid object, i.e. it can be considered as a global cache for  
all objects living on the same grid.  
```csharp
public sealed class GridInitializationContext :
BoSSS.Foundation.IO.IInitializationContext
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GridInitializationContext  

Implements [IInitializationContext](IInitializationContext.md 'BoSSS.Foundation.IO.IInitializationContext')  

| Constructors | |
| :--- | :--- |
| [GridInitializationContext(IGridData)](GridInitializationContext__ctor_Drkz_tbNVkN9IourqG831g.md 'BoSSS.Foundation.IO.GridInitializationContext.GridInitializationContext(BoSSS.Foundation.Grid.IGridData)') | Constructs a new context.<br/> |

| Fields | |
| :--- | :--- |
| [objectDirectory](GridInitializationContext_objectDirectory.md 'BoSSS.Foundation.IO.GridInitializationContext.objectDirectory') | A directory of objects that have already been deserialized within<br/>this context.<br/> |

| Properties | |
| :--- | :--- |
| [GridData](GridInitializationContext_GridData.md 'BoSSS.Foundation.IO.GridInitializationContext.GridData') | Information about the grid.<br/> |

| Methods | |
| :--- | :--- |
| [Add&lt;T&gt;(IInitializer&lt;object&gt;, T)](GridInitializationContext_Add_kKBHZzXRqeaUS7HSOCTuAg.md 'BoSSS.Foundation.IO.GridInitializationContext.Add&lt;T&gt;(BoSSS.Foundation.IO.IInitializer&lt;object&gt;, T)') | See [IInitializationContext](IInitializationContext.md 'BoSSS.Foundation.IO.IInitializationContext') |
| [TryGetValue&lt;T&gt;(IInitializer&lt;object&gt;, T)](GridInitializationContext_TryGetValue_oVuNp+ybs+eyxINpMdTcxg.md 'BoSSS.Foundation.IO.GridInitializationContext.TryGetValue&lt;T&gt;(BoSSS.Foundation.IO.IInitializer&lt;object&gt;, T)') | See [IInitializationContext](IInitializationContext.md 'BoSSS.Foundation.IO.IInitializationContext') |
