# CreateButton Method


Creates new command button



## Definition
**Namespace:** <a href="N_Holixa_ArkDev_InventorCommon_CommandBase">Holixa.ArkDev.InventorCommon.CommandBase</a>  
**Assembly:** Holixa.ArkDev.InventorCommon (in Holixa.ArkDev.InventorCommon.dll) Version: 24.0.0.0 (24.0.0.0)

**C#**
``` C#
public void CreateButton(
	string displayName,
	string internalName,
	CommandTypesEnum commandType,
	Object clientId = null,
	string description = "",
	string toolTip = "",
	Object standardIcon = null,
	Object largeIcon = null,
	bool autoAddToGui = false,
	ButtonDisplayEnum buttonDisplayType = ButtonDisplayEnum.kDisplayTextInLearningMode
)
```
**VB**
``` VB
Public Sub CreateButton ( 
	displayName As String,
	internalName As String,
	commandType As CommandTypesEnum,
	Optional clientId As Object = Nothing,
	Optional description As String = "",
	Optional toolTip As String = "",
	Optional standardIcon As Object = Nothing,
	Optional largeIcon As Object = Nothing,
	Optional autoAddToGui As Boolean = false,
	Optional buttonDisplayType As ButtonDisplayEnum = ButtonDisplayEnum.kDisplayTextInLearningMode
)
```



#### Parameters
<dl><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a></dt><dd>Display name of the button</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a></dt><dd>Internal ID of the button</dd><dt>  CommandTypesEnum</dt><dd>Flags of command type</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  (Optional)</dt><dd>Addin GUID</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>  (Optional)</dt><dd>Description text of the button</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>  (Optional)</dt><dd>Tool tip text of the button</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  (Optional)</dt><dd>Small button icon</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  (Optional)</dt><dd>Large button icon</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a>  (Optional)</dt><dd>Automaticaly add button to AddIns tab</dd><dt>  ButtonDisplayEnum  (Optional)</dt><dd>Display icon, text or both</dd></dl>

#### Implements
<a href="M_Holixa_ArkDev_InventorCommon_CommandBase_ICommand_CreateButton">ICommand.CreateButton(String, String, CommandTypesEnum, Object, String, String, Object, Object, Boolean, ButtonDisplayEnum)</a>  


## See Also


#### Reference
<a href="T_Holixa_ArkDev_InventorCommon_CommandBase_Command">Command Class</a>  
<a href="N_Holixa_ArkDev_InventorCommon_CommandBase">Holixa.ArkDev.InventorCommon.CommandBase Namespace</a>  
