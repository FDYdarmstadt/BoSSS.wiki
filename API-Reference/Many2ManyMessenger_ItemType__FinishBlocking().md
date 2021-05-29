#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Comm](BoSSS_Foundation_Comm.md 'BoSSS.Foundation.Comm').[Many2ManyMessenger&lt;ItemType&gt;](Many2ManyMessenger_ItemType_.md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;')
## Many2ManyMessenger&lt;ItemType&gt;.FinishBlocking() Method
transmission procedure, 3rd (and last) phase;  
receives data and blocks until the transmission is finished;  
after this method returns, another transmission can be started with  
[StartTransmission(int)](Many2ManyMessenger_ItemType__StartTransmission_NdXOuL5OzyB_P4KTY+uJeg.md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.StartTransmission(int)');  
after this method retunes, all buffers are unlocked;  
```csharp
public void FinishBlocking();
```
