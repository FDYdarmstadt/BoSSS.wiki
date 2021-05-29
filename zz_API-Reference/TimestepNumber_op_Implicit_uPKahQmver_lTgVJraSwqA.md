#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[TimestepNumber](TimestepNumber.md 'BoSSS.Foundation.IO.TimestepNumber')
## TimestepNumber.implicit operator TimestepNumber(string) Operator
Implicit conversion time-steps given as strings (integers separated  
by dots).  
```csharp
public static BoSSS.Foundation.IO.TimestepNumber implicit operator TimestepNumber(string numberAsString);
```
#### Parameters
<a name='BoSSS_Foundation_IO_TimestepNumber_op_ImplicitBoSSS_Foundation_IO_TimestepNumber(string)_numberAsString'></a>
`numberAsString` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
A string following the pattern "1", "1.2", "1.2.3" and the like.  
  
#### Returns
[TimestepNumber](TimestepNumber.md 'BoSSS.Foundation.IO.TimestepNumber')  
The parsed time-step number.  
### Remarks
In principle, this shouldn't be an implicit conversion, since it  
can fail. However, it greatly simplifies the usage of the command  
line which should justify this code smell.  
