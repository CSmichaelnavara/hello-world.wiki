# ComponentProperties Constructor


Initializes a new instance of the <a href="T_Holixa_ArkDev_InventorCommon_ComponentProperties">ComponentProperties</a> class.



## Definition
**Namespace:** <a href="N_Holixa_ArkDev_InventorCommon">Holixa.ArkDev.InventorCommon</a>  
**Assembly:** Holixa.ArkDev.InventorCommon (in Holixa.ArkDev.InventorCommon.dll) Version: 24.0.0.0 (24.0.0.0)

**C#**
``` C#
public ComponentProperties(
	Object component
)
```
**VB**
``` VB
Public Sub New ( 
	component As Object
)
```



#### Parameters
<dl><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a></dt><dd>Argument can be Inventor type: <p>Document, ApprenticeServerDocument, ComponentOccurrence, ComponentOccurrenceProxy, DrawingView, BOMRow</p><p>

If BOMRow is entered, the first component definition is used.</p></dd></dl>

## Exceptions
<table>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td>
<td>Invalid iProperties source;component</td></tr>
</table>

## See Also


#### Reference
<a href="T_Holixa_ArkDev_InventorCommon_ComponentProperties">ComponentProperties Class</a>  
<a href="N_Holixa_ArkDev_InventorCommon">Holixa.ArkDev.InventorCommon Namespace</a>  
