# PromptBox Class


Wraps Inventor.CommandManager.PromptMessage functionality This method allows the developer to put up prompt messages (unless the user has suppressed this prompt) much like the Visual Basic MsgBox functionality.



## Definition
**Namespace:** <a href="N_Holixa_ArkDev_InventorCommon_InventorUI">Holixa.ArkDev.InventorCommon.InventorUI</a>  
**Assembly:** Holixa.ArkDev.InventorCommon (in Holixa.ArkDev.InventorCommon.dll) Version: 24.0.0.0 (24.0.0.0)

**C#**
``` C#
public static class PromptBox
```
**VB**
``` VB
Public NotInheritable Class PromptBox
```

<table><tr><td><strong>Inheritance</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  →  PromptBox</td></tr>
</table>



## Example
This sample demonstrates the minimal PromptBox usage. 

**C#**  
``` C#
//Show PromptBox to the user
var result = PromptBox.Show(ThisApplication, "Minimal PromptBox implementation");

//Use PromptBox result
ThisApplication.StatusBarText = $"User select: {result}";
```
 This sample shows using the PromptBox with most options. 

**C#**  
``` C#
//Setup inputs for PromptBox
string messageWithPromptStrings = "Today is %s";
string caption = "Prompt caption";
MessageBoxButtons buttons = MessageBoxButtons.YesNo;
MessageBoxIcon icon = MessageBoxIcon.Information;
MessageBoxDefaultButton defaultButton = MessageBoxDefaultButton.Button1;
PromptMessageRestrictionsEnum restrictions = PromptMessageRestrictionsEnum.kDontAllowNeverAgain;
string[] promptStrings = { DateTime.Now.ToLongDateString() };

//Show PromptBox to the user
var result = PromptBox.Show(ThisApplication, messageWithPromptStrings, caption, buttons, icon, defaultButton, restrictions,
    promptStrings);

//Use PromptBox result
ThisApplication.StatusBarText = $"User select: {result}";
```


## Methods
<table>
<tr>
<td><a href="M_Holixa_ArkDev_InventorCommon_InventorUI_PromptBox_Show">Show</a></td>
<td>Display Inventor native MessageBox</td></tr>
</table>

## See Also


#### Reference
<a href="N_Holixa_ArkDev_InventorCommon_InventorUI">Holixa.ArkDev.InventorCommon.InventorUI Namespace</a>  
