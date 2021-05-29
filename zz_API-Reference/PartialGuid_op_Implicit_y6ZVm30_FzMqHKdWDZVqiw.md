#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[PartialGuid](PartialGuid.md 'BoSSS.Foundation.IO.PartialGuid')
## PartialGuid.implicit operator PartialGuid(string) Operator
Implicit conversion from a string to a partial guid  
```csharp
public static BoSSS.Foundation.IO.PartialGuid implicit operator PartialGuid(string partialGuid);
```
#### Parameters
<a name='BoSSS_Foundation_IO_PartialGuid_op_ImplicitBoSSS_Foundation_IO_PartialGuid(string)_partialGuid'></a>
`partialGuid` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
A string representing a portion of a [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid').  
  
#### Returns
[PartialGuid](PartialGuid.md 'BoSSS.Foundation.IO.PartialGuid')  
A partial guid.  
### Remarks
In some sense, this operator violates the contract for an implicit  
conversion since it may fail if [partialGuid](PartialGuid_op_Implicit_y6ZVm30_FzMqHKdWDZVqiw.md#BoSSS_Foundation_IO_PartialGuid_op_ImplicitBoSSS_Foundation_IO_PartialGuid(string)_partialGuid 'BoSSS.Foundation.IO.PartialGuid.op_Implicit BoSSS.Foundation.IO.PartialGuid(string).partialGuid') is  
not in a suitable format. However, the additional benefit when  
using a console interface outweigh this disadvantage.  
