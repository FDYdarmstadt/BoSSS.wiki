#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[TimestepNumber](TimestepNumber.md 'BoSSS.Foundation.IO.TimestepNumber')
## TimestepNumber.CompareTo(TimestepNumber) Method
Compares two time-steps based on each individual number (cf.  
[TimestepNumber](TimestepNumber.md 'BoSSS.Foundation.IO.TimestepNumber')) in order of their  
significance.  
```csharp
public int CompareTo(BoSSS.Foundation.IO.TimestepNumber other);
```
#### Parameters
<a name='BoSSS_Foundation_IO_TimestepNumber_CompareTo(BoSSS_Foundation_IO_TimestepNumber)_other'></a>
`other` [TimestepNumber](TimestepNumber.md 'BoSSS.Foundation.IO.TimestepNumber')  
The time-step to be compared to  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The result of the integer comparison of the sub-number with the  
highest significance for which the result is not zero.  
