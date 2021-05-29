#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.GetMPIRecvBufferSize(int) Method
For MPI communication; <br />  
Determines the size of the receive buffer that some [Transceiver](Transceiver.md 'BoSSS.Foundation.Comm.Transceiver')  
must allocate;  
```csharp
public abstract int GetMPIRecvBufferSize(int proc);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_GetMPIRecvBufferSize(int)_proc'></a>
`proc` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
MPI processor rank.  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
number of double's in the receive buffer for processor [proc](DGField_GetMPIRecvBufferSize_fjEk4n+no75IE_qB7NWB2A.md#BoSSS_Foundation_DGField_GetMPIRecvBufferSize(int)_proc 'BoSSS.Foundation.DGField.GetMPIRecvBufferSize(int).proc');  
### Remarks
Of course, the size of the receive buffer on this process  
must be equal to the size of the send buffer ([GetMPISendBufferSize(int)](DGField_GetMPISendBufferSize_zl1rZ69oWXvlaXai_EvUuQ.md 'BoSSS.Foundation.DGField.GetMPISendBufferSize(int)'))  
on process [proc](DGField_GetMPIRecvBufferSize_fjEk4n+no75IE_qB7NWB2A.md#BoSSS_Foundation_DGField_GetMPIRecvBufferSize(int)_proc 'BoSSS.Foundation.DGField.GetMPIRecvBufferSize(int).proc'). However, this is not tested, and a   
violation of this rule will possibly result in an MPI error.  
