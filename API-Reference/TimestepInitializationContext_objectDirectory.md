#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[TimestepInitializationContext](TimestepInitializationContext.md 'BoSSS.Foundation.IO.TimestepInitializationContext')
## TimestepInitializationContext.objectDirectory Field
A directory of objects that have already been deserialized within  
this context.  
```csharp
private readonly Dictionary<IInitializer<object>,object> objectDirectory;
```
#### Field Value
[System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[BoSSS.Foundation.IO.IInitializer&lt;](IInitializer_T_.md 'BoSSS.Foundation.IO.IInitializer&lt;T&gt;')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[&gt;](IInitializer_T_.md 'BoSSS.Foundation.IO.IInitializer&lt;T&gt;')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')
### Remarks
Now uses the default equality comparer instead of reference  
comparisons since it is almost impossible to ensure reference  
equality for the initializers after deserialization (i.e., this  
whole construct does not have a point anymore since reference  
equality never holds).  
