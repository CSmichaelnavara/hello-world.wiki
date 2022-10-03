# RibbonUI Class


Wrapper for Inventor ribbon user interface



## Definition
**Namespace:** <a href="N_Holixa_ArkDev_InventorCommon_InventorUI">Holixa.ArkDev.InventorCommon.InventorUI</a>  
**Assembly:** Holixa.ArkDev.InventorCommon (in Holixa.ArkDev.InventorCommon.dll) Version: 24.0.0.0 (24.0.0.0)

**C#**
``` C#
public class RibbonUI : IDisposable
```
**VB**
``` VB
Public Class RibbonUI
	Implements IDisposable
```

<table><tr><td><strong>Inheritance</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  →  RibbonUI</td></tr>
<tr><td><strong>Implements</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.idisposable" target="_blank" rel="noopener noreferrer">IDisposable</a></td></tr>
</table>



## Example
Sample implementation of user interface using RibbonUI wrapper 

**C#**  
``` C#
// Commands
private MinimalCommandSampleCmd minimalCommandSampleCmd;

//Ribbon user interface wrapper
private RibbonUI ribbonUi;

public void Activate(Inventor.ApplicationAddInSite addInSiteObject, bool firstTime)
{
    // This method is called by Inventor when it loads the addin.
    // The AddInSiteObject provides access to the Inventor Application object.
    // The FirstTime flag indicates if the addin is loaded for the first time.

    // Initialize AddIn members.
    inventor = addInSiteObject.Application;

    // TODO: Add ApplicationAddInServer.Activate implementation.
    // e.g. event initialization, command creation etc.

    //Initialize RibbonUI
    ribbonUi = new RibbonUI(inventor, ClientId);

    //Create command instances
    minimalCommandSampleCmd = new MinimalCommandSampleCmd(inventor);

    //Create default command icon
    ICommandIcon commandIcon = new CommandIcon(Resources.Holixa);

    //Create command buttons
    ribbonUi.CreateCommandButton(
        minimalCommandSampleCmd,
        "Minimal command",
        commandIcon,
        "Description of minimal command",
        "ToolTip of minimal command",
        CommandTypesEnum.kQueryOnlyCmdType
    );

    //Create ribbon tab
    var sampleRibbonTab = ribbonUi.CreateRibbonTab(
        ribbonUi.Ribbons.PartRibbon,
        "Holixa Sample Tab",
        "Holixa_SampleTab_IntName"
    );

    //Create ribbon panel
    var sampleRibbonPanel = ribbonUi.CreateRibbonPanel(sampleRibbonTab,
        "Holixa Sample Panel",
        "Holixa_SamplePanel_IntName"
    );

    //Add button to ribbon panel
    sampleRibbonPanel.CommandControls.AddButton(
        minimalCommandSampleCmd.ButtonDefinition,
        true,
        true
    );
}

public void Deactivate()
{
    // This method is called by Inventor when the AddIn is unloaded.
    // The AddIn will be unloaded either manually by the user or
    // when the Inventor session is terminated

    // TODO: Add ApplicationAddInServer.Deactivate implementation
    //Remove all UI components created by ribbonUi
    ribbonUi.Dispose();

    // Release objects.
    inventor = null;

    GC.Collect();
    GC.WaitForPendingFinalizers();
}
```


## Constructors
<table>
<tr>
<td><a href="M_Holixa_ArkDev_InventorCommon_InventorUI_RibbonUI__ctor">RibbonUI</a></td>
<td>Create new instance of RibbonUI</td></tr>
</table>

## Properties
<table>
<tr>
<td><a href="P_Holixa_ArkDev_InventorCommon_InventorUI_RibbonUI_Ribbons">Ribbons</a></td>
<td>Gets strongly typed basic ribbon structure</td></tr>
</table>

## Methods
<table>
<tr>
<td><a href="M_Holixa_ArkDev_InventorCommon_InventorUI_RibbonUI_CreateCommandButton">CreateCommandButton(ICommand, String, ICommandIcon, String, String, CommandTypesEnum)</a></td>
<td>Creates ButtonDefinition to given command and stores its reference for automatic cleanup. Button internal name is based on <em>command</em> Type.FullName</td></tr>
<tr>
<td><a href="M_Holixa_ArkDev_InventorCommon_InventorUI_RibbonUI_CreateCommandButton_1">CreateCommandButton(ICommand, String, String, ICommandIcon, String, String, CommandTypesEnum)</a></td>
<td>Creates ButtonDefinition to given command and stores its reference for automatic cleanup.</td></tr>
<tr>
<td><a href="M_Holixa_ArkDev_InventorCommon_InventorUI_RibbonUI_CreateRibbonPanel">CreateRibbonPanel</a></td>
<td>Method that creates a new RibbonPanel within a <em>ribbonTab</em>. The newly created RibbonPanel is returned. If RibbonPanel with the same given <em>internalName</em> exists, the existing one is returned.</td></tr>
<tr>
<td><a href="M_Holixa_ArkDev_InventorCommon_InventorUI_RibbonUI_CreateRibbonTab">CreateRibbonTab(Ribbon, String, String, String, Boolean, Boolean)</a></td>
<td>Crestes new RibbonTab within a <em>ribbon</em> If RibbonTab with the same <em>internalName</em> exists, the existing one is returned.</td></tr>
<tr>
<td><a href="M_Holixa_ArkDev_InventorCommon_InventorUI_RibbonUI_CreateRibbonTab_1">CreateRibbonTab(String, String, String, String, Boolean, Boolean)</a></td>
<td>Crestes new RibbonTab within a Ribbon with <em>ribbon</em> name. If RibbonTab with the same <em>internalName</em> exists, the existing one is returned.</td></tr>
<tr>
<td><a href="M_Holixa_ArkDev_InventorCommon_InventorUI_RibbonUI_Dispose">Dispose()</a></td>
<td>Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources. <p>In this class all user interface elements are removed.</p></td></tr>
<tr>
<td><a href="M_Holixa_ArkDev_InventorCommon_InventorUI_RibbonUI_Dispose_1">Dispose(Boolean)</a></td>
<td>Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources. <p>In this class all user interface elements are removed.</p></td></tr>
<tr>
<td><a href="M_Holixa_ArkDev_InventorCommon_InventorUI_RibbonUI_Finalize">Finalize</a></td>
<td><br />(Overrides <a href="https://learn.microsoft.com/dotnet/api/system.object.finalize#system-object-finalize" target="_blank" rel="noopener noreferrer">Object.Finalize()</a>)</td></tr>
</table>

## Events
<table>
<tr>
<td><a href="E_Holixa_ArkDev_InventorCommon_InventorUI_RibbonUI_OnEnvironmentChange">OnEnvironmentChange</a></td>
<td>This event is re-fired from UserInterfaceEvents.OnEnvironmentChange</td></tr>
<tr>
<td><a href="E_Holixa_ArkDev_InventorCommon_InventorUI_RibbonUI_OnResetRibbonInterface">OnResetRibbonInterface</a></td>
<td>This event is re-fired from UserInterfaceEvents.OnResetRibbonInterface</td></tr>
</table>

## See Also


#### Reference
<a href="N_Holixa_ArkDev_InventorCommon_InventorUI">Holixa.ArkDev.InventorCommon.InventorUI Namespace</a>  
