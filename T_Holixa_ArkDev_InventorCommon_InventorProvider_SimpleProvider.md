# SimpleProvider Class


Get running or start new instance of Inventor



## Definition
**Namespace:** <a href="N_Holixa_ArkDev_InventorCommon_InventorProvider">Holixa.ArkDev.InventorCommon.InventorProvider</a>  
**Assembly:** Holixa.ArkDev.InventorCommon (in Holixa.ArkDev.InventorCommon.dll) Version: 24.0.0.0 (24.0.0.0)

**C#**
``` C#
public class SimpleProvider : IInventorProvider
```
**VB**
``` VB
Public Class SimpleProvider
	Implements IInventorProvider
```

<table><tr><td><strong>Inheritance</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  →  SimpleProvider</td></tr>
<tr><td><strong>Implements</strong></td><td><a href="T_Holixa_ArkDev_InventorCommon_InventorProvider_IInventorProvider">IInventorProvider</a></td></tr>
</table>



## Example
This sample demonstrates how to get Inventor application instance in console or WinForms application 

**C#**  
``` C#
//Create new SimpleProvider class instance
var simpleProvider = new InventorProvider.SimpleProvider();

//Get running or start new Inventor application instance
var inventor = simpleProvider.GetInventor();

//Use Inventor application as usual
Console.WriteLine(inventor.Caption);
```
 /&gt;

## Constructors
<table>
<tr>
<td><a href="M_Holixa_ArkDev_InventorCommon_InventorProvider_SimpleProvider__ctor">SimpleProvider</a></td>
<td>Creates new instance</td></tr>
</table>

## Methods
<table>
<tr>
<td><a href="M_Holixa_ArkDev_InventorCommon_InventorProvider_SimpleProvider_GetInventor">GetInventor</a></td>
<td>Returns running inventor application</td></tr>
</table>

## See Also


#### Reference
<a href="N_Holixa_ArkDev_InventorCommon_InventorProvider">Holixa.ArkDev.InventorCommon.InventorProvider Namespace</a>  
