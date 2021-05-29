#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[TimestepNumber](TimestepNumber.md 'BoSSS.Foundation.IO.TimestepNumber')
## TimestepNumber.NextNumber(uint) Method
Returns the next number if level [level](TimestepNumber_NextNumber_YLu+740UzjX2dy+QOPgmVg.md#BoSSS_Foundation_IO_TimestepNumber_NextNumber(uint)_level 'BoSSS.Foundation.IO.TimestepNumber.NextNumber(uint).level') is  
advanced  
```csharp
public BoSSS.Foundation.IO.TimestepNumber NextNumber(uint level);
```
#### Parameters
<a name='BoSSS_Foundation_IO_TimestepNumber_NextNumber(uint)_level'></a>
`level` [System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')  
The time-step level to be advanced (e.g., 0 for time-step, 1 for  
an iteration within a time-step, and 2 for an inner iteration  
within an outer iteration within a time-step)  
  
#### Returns
[TimestepNumber](TimestepNumber.md 'BoSSS.Foundation.IO.TimestepNumber')  
A new time-step number where the [level](TimestepNumber_NextNumber_YLu+740UzjX2dy+QOPgmVg.md#BoSSS_Foundation_IO_TimestepNumber_NextNumber(uint)_level 'BoSSS.Foundation.IO.TimestepNumber.NextNumber(uint).level')-th number  
in [Item(System.Int32)](https://docs.microsoft.com/en-us/dotnet/api/Item#Item_System_Int32_ 'Item(System.Int32)') is incremented by one.  
