# CreateRibbonPanel Method


Method that creates a new RibbonPanel within a *ribbonTab*. The newly created RibbonPanel is returned. If RibbonPanel with the same given *internalName* exists, the existing one is returned.



## Definition
**Namespace:** <a href="N_Holixa_ArkDev_InventorCommon_InventorUI">Holixa.ArkDev.InventorCommon.InventorUI</a>  
**Assembly:** Holixa.ArkDev.InventorCommon (in Holixa.ArkDev.InventorCommon.dll) Version: 24.0.0.0 (24.0.0.0)

**C#**
``` C#
public RibbonPanel CreateRibbonPanel(
	RibbonTab ribbonTab,
	string displayName,
	string internalName,
	string targetPanelInternalName = "",
	bool insertBeforeTargetPanel = false
)
```
**VB**
``` VB
Public Function CreateRibbonPanel ( 
	ribbonTab As RibbonTab,
	displayName As String,
	internalName As String,
	Optional targetPanelInternalName As String = "",
	Optional insertBeforeTargetPanel As Boolean = false
) As RibbonPanel
```



#### Parameters
<dl><dt>  RibbonTab</dt><dd /><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a></dt><dd>Input string that defines the display name of the ribbon panel. This is the name that is displayed to the user and should be localized for different locales.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a></dt><dd>Input string that defines the unique internal name of the ribbon panel. This is the internal name and is not displayed to the user. The name must be unique with respect to all other ribbon panels within the tab. The name should remain constant in all locales so it can be used to find a specific panel.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>  (Optional)</dt><dd>Optional input String that specifies the internal name of an existing panel to position the new panel next to. If specified, the InsertBeforeTargetPanel argument indicates whether to place the new panel before or after the target panel. If not specified, the new panel is positioned at the end. This is an optional argument whose default value is "".</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a>  (Optional)</dt><dd>Optional input Boolean that specifies whether to position the new panel before or after the target ribbon panel. The argument defaults to False and is not used if the TargetPanelInternalName argument is not specified. This is an optional argument whose default value is False.</dd></dl>

#### Return Value
RibbonPanel  
Returns existing on newly created RibbonPanel within a *ribbonTab*

## See Also


#### Reference
<a href="T_Holixa_ArkDev_InventorCommon_InventorUI_RibbonUI">RibbonUI Class</a>  
<a href="N_Holixa_ArkDev_InventorCommon_InventorUI">Holixa.ArkDev.InventorCommon.InventorUI Namespace</a>  
