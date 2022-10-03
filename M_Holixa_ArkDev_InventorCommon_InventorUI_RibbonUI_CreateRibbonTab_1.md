# CreateRibbonTab(String, String, String, String, Boolean, Boolean) Method


Crestes new RibbonTab within a Ribbon with *ribbon* name. If RibbonTab with the same *internalName* exists, the existing one is returned.



## Definition
**Namespace:** <a href="N_Holixa_ArkDev_InventorCommon_InventorUI">Holixa.ArkDev.InventorCommon.InventorUI</a>  
**Assembly:** Holixa.ArkDev.InventorCommon (in Holixa.ArkDev.InventorCommon.dll) Version: 24.0.0.0 (24.0.0.0)

**C#**
``` C#
public RibbonTab CreateRibbonTab(
	string ribbon,
	string displayName,
	string internalName,
	string targetTabInternalName = "",
	bool insertBefore = false,
	bool contextual = false
)
```
**VB**
``` VB
Public Function CreateRibbonTab ( 
	ribbon As String,
	displayName As String,
	internalName As String,
	Optional targetTabInternalName As String = "",
	Optional insertBefore As Boolean = false,
	Optional contextual As Boolean = false
) As RibbonTab
```



#### Parameters
<dl><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a></dt><dd>Internal name of the Ribbon where the RibbonTab should be created. It can be one of the following values: <p>"ZeroDoc"</p><p>"Part"</p><p>"Assembly"</p><p>"Drawing"</p><p>"Presentation"</p><p>"iFeatures"</p><p>"UnknownDocument"</p></dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">

String</a></dt><dd>Input string that defines the display name of the ribbon tab. This is the name that is displayed to the user and should be localized for different locales.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a></dt><dd>Input string that defines the unique \internal name of the ribbon tab. This is the internal name and is not displayed to the user. The name must be unique with respect to all other ribbon tabs. The name should remain constant in all locales so it can be used to find a specific tab.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>  (Optional)</dt><dd>Optional input String that specifies the internal name of an existing tab to position the new tab next to. If specified, the InsertBeforeTargetTab argument indicates whether to place the new tab before or after the specified tab. If not specified, the new tab is positioned at the end. This is an optional argument whose default value is "".</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a>  (Optional)</dt><dd>Optional input Boolean that specifies whether to position the new tab before or after the target ribbon tab. The argument defaults to False and is not used if the TargetTabInternalName argument is not specified. This is an optional argument whose default value is False.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a>  (Optional)</dt><dd>Optional input Boolean that specifies whether this is a contextual tab. Contextual tabs, such as the Sketch tab in the Sketch environment, come and go based on the current environment. They are displayed in a different color to indicate to the user that this is not a permanent tab. If not provided, this argument defaults to False. If a value of False is provided, the tab is added visibly. If a value of True is provided, the tab is added invisibly. Contextual tabs should then be added to the Environment.AdditionalVisibleRibbonTabs so that they show up visible in the appropriate environment(s). This is an optional argument whose default value is False.</dd></dl>

#### Return Value
RibbonTab  
\[Missing &lt;returns&gt; documentation for "M:Holixa.ArkDev.InventorCommon.InventorUI.RibbonUI.CreateRibbonTab(System.String,System.String,System.String,System.String,System.Boolean,System.Boolean)"\]

## Exceptions
<table>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td>
<td /></tr>
</table>

## See Also


#### Reference
<a href="T_Holixa_ArkDev_InventorCommon_InventorUI_RibbonUI">RibbonUI Class</a>  
<a href="Overload_Holixa_ArkDev_InventorCommon_InventorUI_RibbonUI_CreateRibbonTab">CreateRibbonTab Overload</a>  
<a href="N_Holixa_ArkDev_InventorCommon_InventorUI">Holixa.ArkDev.InventorCommon.InventorUI Namespace</a>  
