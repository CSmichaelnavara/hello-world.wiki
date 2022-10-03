# ShowCommandDialog Method


Similar function to the ShowDialog(IWin32Window owner), but enables to enable owner window using method EnableOwner(bool enable = true)



## Definition
**Namespace:** <a href="N_Holixa_ArkDev_InventorCommon_CommandBase">Holixa.ArkDev.InventorCommon.CommandBase</a>  
**Assembly:** Holixa.ArkDev.InventorCommon (in Holixa.ArkDev.InventorCommon.dll) Version: 24.0.0.0 (24.0.0.0)

**C#**
``` C#
public DialogResult ShowCommandDialog(
	IWin32Window appMainWindow
)
```
**VB**
``` VB
Public Function ShowCommandDialog ( 
	appMainWindow As IWin32Window
) As DialogResult
```



#### Parameters
<dl><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.windows.forms.iwin32window" target="_blank" rel="noopener noreferrer">IWin32Window</a></dt><dd>Parent window</dd></dl>

#### Return Value
<a href="https://learn.microsoft.com/dotnet/api/system.windows.forms.dialogresult" target="_blank" rel="noopener noreferrer">DialogResult</a>  
Result is the same as ShowDialog function

## See Also


#### Reference
<a href="T_Holixa_ArkDev_InventorCommon_CommandBase_CommandDialog">CommandDialog Class</a>  
<a href="N_Holixa_ArkDev_InventorCommon_CommandBase">Holixa.ArkDev.InventorCommon.CommandBase Namespace</a>  
