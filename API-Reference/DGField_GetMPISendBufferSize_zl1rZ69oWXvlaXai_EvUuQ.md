#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.GetMPISendBufferSize(int) Method
For MPI communication; <br />  
Determines the size of the receive buffer that some [Transceiver](Transceiver.md 'BoSSS.Foundation.Comm.Transceiver')  
must allocate;  
```csharp
public abstract int GetMPISendBufferSize(int proc);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_GetMPISendBufferSize(int)_proc'></a>
`proc` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
number of double's in the send buffer for processor [proc](DGField_GetMPISendBufferSize_zl1rZ69oWXvlaXai_EvUuQ.md#BoSSS_Foundation_DGField_GetMPISendBufferSize(int)_proc 'BoSSS.Foundation.DGField.GetMPISendBufferSize(int).proc');  
### Remarks
Of course, the size of the send buffer on this process  
must be equal to the size of the receive buffer ([GetMPIRecvBufferSize(int)](DGField_GetMPIRecvBufferSize_fjEk4n+no75IE_qB7NWB2A.md 'BoSSS.Foundation.DGField.GetMPIRecvBufferSize(int)'))  
on process [proc](DGField_GetMPISendBufferSize_zl1rZ69oWXvlaXai_EvUuQ.md#BoSSS_Foundation_DGField_GetMPISendBufferSize(int)_proc 'BoSSS.Foundation.DGField.GetMPISendBufferSize(int).proc'). However, this is not tested, and a   
violation of this rule will possibly result in an MPI error.  
