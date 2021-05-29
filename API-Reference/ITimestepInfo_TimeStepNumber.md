#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[ITimestepInfo](ITimestepInfo.md 'BoSSS.Foundation.IO.ITimestepInfo')
## ITimestepInfo.TimeStepNumber Property
The time-step index/number is represented by the first entry in the  
array. In order to handle inner iterations (and possibly inner  
iterations of inner iterations, and so on), the subsequent array  
elements can be used. E.g. time-step 12 with solver iteration 2323  
and sub-iteration 369 would be Indices == [12, 2323, 369].  
```csharp
BoSSS.Foundation.IO.TimestepNumber TimeStepNumber { get; }
```
#### Property Value
[TimestepNumber](TimestepNumber.md 'BoSSS.Foundation.IO.TimestepNumber')
