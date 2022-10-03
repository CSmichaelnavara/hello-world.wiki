# CreateCommandButton(ICommand, String, String, ICommandIcon, String, String, CommandTypesEnum) Method


Creates ButtonDefinition to given command and stores its reference for automatic cleanup.



## Definition
**Namespace:** <a href="N_Holixa_ArkDev_InventorCommon_InventorUI">Holixa.ArkDev.InventorCommon.InventorUI</a>  
**Assembly:** Holixa.ArkDev.InventorCommon (in Holixa.ArkDev.InventorCommon.dll) Version: 24.0.0.0 (24.0.0.0)

**C#**
``` C#
public void CreateCommandButton(
	ICommand command,
	string displayName,
	string internalName,
	ICommandIcon icon = null,
	string description = "",
	string toolTip = "",
	CommandTypesEnum commandType = CommandTypesEnum.kEditMaskCmdType
)
```
**VB**
``` VB
Public Sub CreateCommandButton ( 
	command As ICommand,
	displayName As String,
	internalName As String,
	Optional icon As ICommandIcon = Nothing,
	Optional description As String = "",
	Optional toolTip As String = "",
	Optional commandType As CommandTypesEnum = CommandTypesEnum.kEditMaskCmdType
)
```



#### Parameters
<dl><dt>  <a href="T_Holixa_ArkDev_InventorCommon_CommandBase_ICommand">ICommand</a></dt><dd>Command instance</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a></dt><dd>Input String that specifies the display name associated with this definition. The display name is the text that is displayed to the user. Because this string is displayed to the user, you should consider localizing it for different languages.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a></dt><dd>Input String value that defines the unique name of the definition. This name is never displayed to the user. The name must be unique with respect to all other control definitions and command bars in Inventor. Because of the uniqueness requirement, it is recommended that you add your application name to the name to help eliminate naming conflicts. For example instead of the name "Analyze" it might be "ACMEAnalyze".</dd><dt>  <a href="T_Holixa_ArkDev_InventorCommon_CommandBase_ICommandIcon">ICommandIcon</a>  (Optional)</dt><dd><a href="T_Holixa_ArkDev_InventorCommon_CommandBase_ICommandIcon">ICommandIcon</a> which contains small (16 x 16 px) and large (32 x 32 px) icon for button. This is an optional argument whose default value is NULL.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>  (Optional)</dt><dd>Optional input String that specifies the description text for this definition. The description text is displayed in the status bar when the mouse is moved over a control associated with the definition. If not supplied the display name will be used for the description text. This is an optional argument whose default value is "".</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>  (Optional)</dt><dd>Optional input String that specifies the tool tip text for this definition. If not supplied the display name will be used for the tool tip text. This is an optional argument whose default value is "".</dd><dt>  CommandTypesEnum  (Optional)</dt><dd>Input that sets the classification for this ControlDefinition. These classifications are bits and can be combined to designate that a command falls within more than one classification. This is an optional argument whose default value is CommandTypesEnum.kEditMaskCmdType</dd></dl>

## See Also


#### Reference
<a href="T_Holixa_ArkDev_InventorCommon_InventorUI_RibbonUI">RibbonUI Class</a>  
<a href="Overload_Holixa_ArkDev_InventorCommon_InventorUI_RibbonUI_CreateCommandButton">CreateCommandButton Overload</a>  
<a href="N_Holixa_ArkDev_InventorCommon_InventorUI">Holixa.ArkDev.InventorCommon.InventorUI Namespace</a>  
