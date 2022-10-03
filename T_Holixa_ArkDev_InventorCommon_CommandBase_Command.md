# Command Class


Base class for Inventor AddIn commands



## Definition
**Namespace:** <a href="N_Holixa_ArkDev_InventorCommon_CommandBase">Holixa.ArkDev.InventorCommon.CommandBase</a>  
**Assembly:** Holixa.ArkDev.InventorCommon (in Holixa.ArkDev.InventorCommon.dll) Version: 24.0.0.0 (24.0.0.0)

**C#**
``` C#
public abstract class Command : ICommand
```
**VB**
``` VB
Public MustInherit Class Command
	Implements ICommand
```

<table><tr><td><strong>Inheritance</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  →  Command</td></tr>
<tr><td><strong>Implements</strong></td><td><a href="T_Holixa_ArkDev_InventorCommon_CommandBase_ICommand">ICommand</a></td></tr>
</table>



## Example
This sample demonstrates minimal Command implementation 

**C#**  
``` C#
internal class MinimalCommandSampleCmd : Command
{
    public MinimalCommandSampleCmd(Application inventor) : base(inventor)
    {
    }

    protected override void ExecuteCommand(NameValueMap context)
    {
        PromptBox.Show(inventor, "Minimal command implementation");
    }

}
```
 This sample demonstrates more complex Command implementation with some advanced possibilities. 
This is especially useful when you want to create your own abstract base class for commands


**C#**  
``` C#
internal class AdvancedCommandSampleCmd : Command
{
    public AdvancedCommandSampleCmd(Application inventor) : base(inventor)
    {
    }

    public override void CommandStarted()
    {
        base.CommandStarted();

        //Implement your custom pre-execution tasks here
        PromptBox.Show(ThisApplication, "Command start", icon: MessageBoxIcon.Information);
    }

    protected override void CommandFailed(Exception ex)
    {
        base.CommandFailed(ex);

        //Add custom error handling.
        //For example write exception to log
        PromptBox.Show(ThisApplication, "Custom error handler", "", icon: MessageBoxIcon.Error);
    }

    protected override void CommandSucessful()
    {
        base.CommandSucessful();

        //Implement your custom post-execution tasks here
        PromptBox.Show(ThisApplication, "Command completed successfuly", icon: MessageBoxIcon.Information);
    }

    protected override void ExecuteCommand(NameValueMap context)
    {
        //Implement your custom command bussiness logic here
        var dialogResult = PromptBox.Show(ThisApplication, "Throw ApplicationException?", "",
            MessageBoxButtons.YesNo, MessageBoxIcon.Question);

        if (dialogResult == DialogResult.Yes)
            throw new ApplicationException("This is expected exception to test error handling");
    }
}
```


## Constructors
<table>
<tr>
<td><a href="M_Holixa_ArkDev_InventorCommon_CommandBase_Command__ctor">Command</a></td>
<td>Creates new addin command</td></tr>
</table>

## Properties
<table>
<tr>
<td><a href="P_Holixa_ArkDev_InventorCommon_CommandBase_Command_ButtonDefinition">ButtonDefinition</a></td>
<td>Gets the command button associated with this command</td></tr>
<tr>
<td><a href="P_Holixa_ArkDev_InventorCommon_CommandBase_Command_InventorMainWindow">InventorMainWindow</a></td>
<td>Returns wrapper for display form as child window of Inventor</td></tr>
<tr>
<td><a href="P_Holixa_ArkDev_InventorCommon_CommandBase_Command_ThisApplication">ThisApplication</a></td>
<td>Gets the Inventor application instance</td></tr>
</table>

## Methods
<table>
<tr>
<td><a href="M_Holixa_ArkDev_InventorCommon_CommandBase_Command_ButtonDefinition_OnExecute">ButtonDefinition_OnExecute</a></td>
<td>Button press handler</td></tr>
<tr>
<td><a href="M_Holixa_ArkDev_InventorCommon_CommandBase_Command_CommandFailed">CommandFailed</a></td>
<td>Method called when command failed with unhadled exception <p>In derived classes the behavior can be changed</p></td></tr>
<tr>
<td><a href="M_Holixa_ArkDev_InventorCommon_CommandBase_Command_CommandStarted">CommandStarted</a></td>
<td>Method called when command starts <p>In derived classes the behavior can be changed</p></td></tr>
<tr>
<td><a href="M_Holixa_ArkDev_InventorCommon_CommandBase_Command_CommandSucessful">CommandSucessful</a></td>
<td>Method called when command successfuly finished <p>In derived classes the behavior can be changed</p></td></tr>
<tr>
<td><a href="M_Holixa_ArkDev_InventorCommon_CommandBase_Command_CreateButton">CreateButton</a></td>
<td>Creates new command button</td></tr>
<tr>
<td><a href="M_Holixa_ArkDev_InventorCommon_CommandBase_Command_ExecuteCommand">ExecuteCommand</a></td>
<td>Method called when command button was pressed <p>In derived classes this method must be implemented</p></td></tr>
<tr>
<td><a href="M_Holixa_ArkDev_InventorCommon_CommandBase_Command_CheckExistingButtonDefinition">CheckExistingButtonDefinition</a></td>
<td>Checks if the control definition with the given internalName exists. <p>In derived classes the behavior can be changed</p></td></tr>
<tr>
<td><a href="M_Holixa_ArkDev_InventorCommon_CommandBase_Command_RemoveButton">RemoveButton</a></td>
<td>Removes command button</td></tr>
</table>

## Fields
<table>
<tr>
<td><a href="F_Holixa_ArkDev_InventorCommon_CommandBase_Command_inventor">inventor</a></td>
<td>Gets the Inventor application instance. Exposed by ThisApplication property</td></tr>
</table>

## See Also


#### Reference
<a href="N_Holixa_ArkDev_InventorCommon_CommandBase">Holixa.ArkDev.InventorCommon.CommandBase Namespace</a>  
