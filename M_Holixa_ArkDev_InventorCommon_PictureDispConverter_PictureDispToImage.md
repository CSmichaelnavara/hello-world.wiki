# PictureDispToImage Method


Converts IPictureDisp to Image if it is possible



## Definition
**Namespace:** <a href="N_Holixa_ArkDev_InventorCommon">Holixa.ArkDev.InventorCommon</a>  
**Assembly:** Holixa.ArkDev.InventorCommon (in Holixa.ArkDev.InventorCommon.dll) Version: 24.0.0.0 (24.0.0.0)

**C#**
``` C#
public static Image PictureDispToImage(
	IPictureDisp pictureDisp
)
```
**VB**
``` VB
Public Shared Function PictureDispToImage ( 
	pictureDisp As IPictureDisp
) As Image
```



#### Parameters
<dl><dt>  IPictureDisp</dt><dd>Converted image</dd></dl>

#### Return Value
<a href="https://learn.microsoft.com/dotnet/api/system.drawing.image" target="_blank" rel="noopener noreferrer">Image</a>  
Returns Image if pictureDisp.Type=1. Otherwise returns null

## See Also


#### Reference
<a href="T_Holixa_ArkDev_InventorCommon_PictureDispConverter">PictureDispConverter Class</a>  
<a href="N_Holixa_ArkDev_InventorCommon">Holixa.ArkDev.InventorCommon Namespace</a>  
