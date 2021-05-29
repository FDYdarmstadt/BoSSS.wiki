#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[TimestepProxy](TimestepProxy.md 'BoSSS.Foundation.IO.TimestepProxy')
## TimestepProxy.WriteTime Property
See [WriteTime](TimestepInfo_WriteTime.md 'BoSSS.Foundation.IO.TimestepInfo.WriteTime')
```csharp
public System.DateTime WriteTime { get; set; }
```
#### Property Value
[System.DateTime](https://docs.microsoft.com/en-us/dotnet/api/System.DateTime 'System.DateTime')

Implements [WriteTime](IDatabaseEntityInfo_T__WriteTime.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;.WriteTime')  
### Remarks
Note that retrieving this value does not cause deserialization of  
[realTimestepInfo](TimestepProxy_realTimestepInfo.md 'BoSSS.Foundation.IO.TimestepProxy.realTimestepInfo'), while setting this value obviously  
has to do so.  
