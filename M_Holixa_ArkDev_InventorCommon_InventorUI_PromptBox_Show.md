# Show Method


Display Inventor native MessageBox



## Definition
**Namespace:** <a href="N_Holixa_ArkDev_InventorCommon_InventorUI">Holixa.ArkDev.InventorCommon.InventorUI</a>  
**Assembly:** Holixa.ArkDev.InventorCommon (in Holixa.ArkDev.InventorCommon.dll) Version: 24.0.0.0 (24.0.0.0)

**C#**
``` C#
public static DialogResult Show(
	Application inventor,
	string text,
	string caption = "",
	MessageBoxButtons buttons = MessageBoxButtons.OK,
	MessageBoxIcon icon = MessageBoxIcon.None,
	MessageBoxDefaultButton defaultButton = MessageBoxDefaultButton.Button1,
	PromptMessageRestrictionsEnum restrictions = PromptMessageRestrictionsEnum.kNoRestrictions,
	string[] promptStrings = null
)
```
**VB**
``` VB
Public Shared Function Show ( 
	inventor As Application,
	text As String,
	Optional caption As String = "",
	Optional buttons As MessageBoxButtons = MessageBoxButtons.OK,
	Optional icon As MessageBoxIcon = MessageBoxIcon.None,
	Optional defaultButton As MessageBoxDefaultButton = MessageBoxDefaultButton.Button1,
	Optional restrictions As PromptMessageRestrictionsEnum = PromptMessageRestrictionsEnum.kNoRestrictions,
	Optional promptStrings As String() = Nothing
) As DialogResult
```



#### Parameters
<dl><dt>  Application</dt><dd>Application instance</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a></dt><dd>Message text. %s is replaced by the elements from <em>promptStrings</em></dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>  (Optional)</dt><dd>Messagebox title</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.windows.forms.messageboxbuttons" target="_blank" rel="noopener noreferrer">MessageBoxButtons</a>  (Optional)</dt><dd>One of the System.Windows.Forms.MessageBoxButtons values that specifies which buttons to display in the message box.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.windows.forms.messageboxicon" target="_blank" rel="noopener noreferrer">MessageBoxIcon</a>  (Optional)</dt><dd>One of the System.Windows.Forms.MessageBoxIcon values that specifies which icon to display in the message box.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.windows.forms.messageboxdefaultbutton" target="_blank" rel="noopener noreferrer">MessageBoxDefaultButton</a>  (Optional)</dt><dd>One of the System.Windows.Forms.MessageBoxDefaultButton values that specifies the default button for the message box.</dd><dt>  PromptMessageRestrictionsEnum  (Optional)</dt><dd>&gt;Combination of the PromptMessageRestrictionsEnum</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>[]  (Optional)</dt><dd>Strings for replace %s in text</dd></dl>

#### Return Value
<a href="https://learn.microsoft.com/dotnet/api/system.windows.forms.dialogresult" target="_blank" rel="noopener noreferrer">DialogResult</a>  
One of the System.Windows.Forms.DialogResult values.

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


## See Also


#### Reference
<a href="T_Holixa_ArkDev_InventorCommon_InventorUI_PromptBox">PromptBox Class</a>  
<a href="N_Holixa_ArkDev_InventorCommon_InventorUI">Holixa.ArkDev.InventorCommon.InventorUI Namespace</a>  
