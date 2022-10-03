# PictureDispToIcon Method


Converts IPictureDisp to Icon if it is possible



## Definition
**Namespace:** <a href="N_Holixa_ArkDev_InventorCommon">Holixa.ArkDev.InventorCommon</a>  
**Assembly:** Holixa.ArkDev.InventorCommon (in Holixa.ArkDev.InventorCommon.dll) Version: 24.0.0.0 (24.0.0.0)

**C#**
``` C#
public static Icon PictureDispToIcon(
	IPictureDisp pictureDisp
)
```
**VB**
``` VB
Public Shared Function PictureDispToIcon ( 
	pictureDisp As IPictureDisp
) As Icon
```



#### Parameters
<dl><dt>  IPictureDisp</dt><dd>Converted icon</dd></dl>

#### Return Value
<a href="https://learn.microsoft.com/dotnet/api/system.drawing.icon" target="_blank" rel="noopener noreferrer">Icon</a>  
Returns Image if pictureDisp.Type=3. Otherwise returns null

## See Also


#### Reference
<a href="T_Holixa_ArkDev_InventorCommon_PictureDispConverter">PictureDispConverter Class</a>  
<a href="N_Holixa_ArkDev_InventorCommon">Holixa.ArkDev.InventorCommon Namespace</a>  
