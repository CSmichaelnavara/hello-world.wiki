# CheckExistingButtonDefinition Method


Checks if the control definition with the given internalName exists. 
In derived classes the behavior can be changed




## Definition
**Namespace:** <a href="N_Holixa_ArkDev_InventorCommon_CommandBase">Holixa.ArkDev.InventorCommon.CommandBase</a>  
**Assembly:** Holixa.ArkDev.InventorCommon (in Holixa.ArkDev.InventorCommon.dll) Version: 24.0.0.0 (24.0.0.0)

**C#**
``` C#
protected virtual void CheckExistingButtonDefinition(
	string internalName
)
```
**VB**
``` VB
Protected Overridable Sub CheckExistingButtonDefinition ( 
	internalName As String
)
```



#### Parameters
<dl><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a></dt><dd>Internal name of the control definition.</dd></dl>

## Exceptions
<table>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td>
<td>When control definition with the same internal name exists, exception is thrown.</td></tr>
</table>

## See Also


#### Reference
<a href="T_Holixa_ArkDev_InventorCommon_CommandBase_Command">Command Class</a>  
<a href="N_Holixa_ArkDev_InventorCommon_CommandBase">Holixa.ArkDev.InventorCommon.CommandBase Namespace</a>  
